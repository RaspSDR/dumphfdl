include(CheckCCompilerFlag)
include(CheckIncludeFile)
include(CheckSymbolExists)
include(CheckCSourceRuns)
include(TestBigEndian)
list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/CMakeModules")
set(CMAKE_EXPORT_COMPILE_COMMANDS 1)

# strdup, pthread_barriers
add_definitions(-D_XOPEN_SOURCE=600)

# strsep
if(APPLE)
	add_definitions(-D_DARWIN_C_SOURCE)
elseif(UNIX)
	add_definitions(-D_DEFAULT_SOURCE)
endif()

if(UNIX OR MINGW)
	add_definitions(-D_FILE_OFFSET_BITS=64)
endif()

find_library(LIBM m REQUIRED)

find_library(LIBPTHREAD pthread REQUIRED)
CHECK_C_COMPILER_FLAG(-pthread CC_HAS_PTHREAD)
if(CC_HAS_PTHREAD)
	add_definitions(-pthread)
endif()

CHECK_C_COMPILER_FLAG(-ffast-math CC_HAS_FFAST_MATH)
if(CC_HAS_FFAST_MATH)
	add_definitions(-ffast-math)
endif()

CHECK_C_COMPILER_FLAG(-fno-common CC_HAS_FNO_COMMON)
if(CC_HAS_FNO_COMMON)
	add_definitions(-fno-common)
endif()

set(CMAKE_REQUIRED_FLAGS_ORIG ${CMAKE_REQUIRED_FLAGS})
if(CC_HAS_PTHREAD)
	set(CMAKE_REQUIRED_FLAGS "${CMAKE_REQUIRED_FLAGS} -pthread")
endif()
CHECK_SYMBOL_EXISTS(pthread_barrier_wait pthread.h HAVE_PTHREAD_BARRIERS)
if(NOT HAVE_PTHREAD_BARRIERS)
	list(APPEND dumphfdl_extra_sources pthread_barrier.c)
endif()
set(CMAKE_REQUIRED_FLAGS ${CMAKE_REQUIRED_FLAGS_ORIG})

if(DATADUMPS)
	list(APPEND dumphfdl_extra_sources dumpfile.c)
endif()

include(ExternalProject)
find_package(PkgConfig REQUIRED)

pkg_check_modules(ZLIB REQUIRED zlib)

#find_package(LiquidDSP REQUIRED)
#set(LiquidDSP_LIBRARIES liquid-dsp/lib/libliquid.a)
pkg_check_modules(LiquidDSP OPTIONAL libliquid-not)

# An ExternalProject step runs in the build process, which does not inherit the
# cross toolchain of the parent build, so the compilers and, for CMake children,
# the toolchain file itself have to be handed over explicitly.
set(DEPS_ENV CC=${CMAKE_C_COMPILER} CXX=${CMAKE_CXX_COMPILER} AR=${CMAKE_AR} RANLIB=${CMAKE_RANLIB})
if(CMAKE_CROSSCOMPILING)
    set(DEPS_CONFIGURE_HOST --host=${KIWI_AUTOTOOLS_HOST})
else()
    set(DEPS_CONFIGURE_HOST "")
endif()
if(CMAKE_TOOLCHAIN_FILE)
    set(DEPS_TOOLCHAIN -DCMAKE_TOOLCHAIN_FILE=${CMAKE_TOOLCHAIN_FILE})
    if(DEFINED ALPINE_ROOT)
        # a toolchain file that needs a sysroot path gets it the same way
        set(DEPS_TOOLCHAIN ${DEPS_TOOLCHAIN} -DALPINE_ROOT=${ALPINE_ROOT})
    endif()
else()
    set(DEPS_TOOLCHAIN "")
endif()

if (NOT LIQUIDDSP_FOUND)
	message(STATUS "LiquidDSP not found, Build libquiddsp")
	ExternalProject_Add(
        liquid-dsp
        URL https://github.com/jgaeddert/liquid-dsp/archive/refs/tags/v1.5.0.tar.gz
        PATCH_COMMAND  patch -p1 < ${CMAKE_CURRENT_LIST_DIR}/../patches/liquid.patch
        CONFIGURE_COMMAND ${CMAKE_COMMAND} -E env ${DEPS_ENV}
            sh -c "cd <SOURCE_DIR> && ./bootstrap.sh && ./configure --prefix=${CMAKE_BINARY_DIR}/liquid-dsp ${DEPS_CONFIGURE_HOST}"
        DOWNLOAD_EXTRACT_TIMESTAMP false
        BUILD_COMMAND make -C <SOURCE_DIR>
        INSTALL_COMMAND make install -C <SOURCE_DIR>
    )

    set(LiquidDSP_INCLUDE_DIR ${CMAKE_BINARY_DIR}/liquid-dsp/include)
    set(LiquidDSP_LIB_DIR ${CMAKE_BINARY_DIR}/liquid-dsp/lib)
	set(LiquidDSP_LIBRARIES ${LiquidDSP_LIB_DIR}/libliquid.so)
	list(APPEND dumphfdl_dependencies liquid-dsp)
endif()
list(APPEND dumphfdl_extra_libs ${LiquidDSP_LIBRARIES})
list(APPEND dumphfdl_include_dirs ${LiquidDSP_INCLUDE_DIR})
list(APPEND link_dirs ${LiquidDSP_LIB_DIR})

set(FFT_LIBRARY "fftw" CACHE STRING "Specify which library shall be used for FFT computation")
if(FFT_LIBRARY STREQUAL "fftw")
	pkg_check_modules(FFTW REQUIRED fftw3f)
	list(APPEND dumphfdl_extra_sources fft_fftw.c)
	#list(APPEND dumphfdl_extra_libs ${FFTW_LIBRARIES})
	list(APPEND dumphfdl_extra_libs libfftw3f.a libfftw3f_threads.a)
	list(APPEND dumphfdl_include_dirs ${FFTW_INCLUDE_DIRS})
	list(APPEND link_dirs ${FFTW_LIBRARY_DIRS})
	find_library(FFTW3F_THREADS_FOUND fftw3f_threads)
	if(FFTW3F_THREADS_FOUND)
		list(APPEND dumphfdl_extra_libs fftw3f_threads)
		set(WITH_FFTW3F_THREADS TRUE)
	else()
		message(WARNING "libfftw3f_threads library not found, single-threaded implementation will be used")
		set(WITH_FFTW3F_THREADS FALSE)
	endif()
else()
	message(FATAL_ERROR "Unknown FFT library: ${FFT_LIBRARY}")
endif()

pkg_check_modules(ACARS OPTIONAL libacars-2>=2.1.0)
if(NOT ACARS_FOUND)
    ExternalProject_Add(
        libacars
        URL https://github.com/szpajder/libacars/archive/refs/tags/v2.2.0.tar.gz
        PATCH_COMMAND  patch -p1 < ${CMAKE_CURRENT_LIST_DIR}/../patches/libacars.patch
        DOWNLOAD_EXTRACT_TIMESTAMP false
        CMAKE_ARGS
            ${DEPS_TOOLCHAIN}
            -DCMAKE_INSTALL_PREFIX=${CMAKE_BINARY_DIR}/libacars
			-DLIBXML2=OFF
			-DJANSSON=OFF
            -DBUILD_SHARED_LIBS=OFF  # Ensure static library is built
    )

	pkg_check_modules(ZLIB REQUIRED zlib)
    set(ACARS_INCLUDE_DIRS ${CMAKE_BINARY_DIR}/libacars/include/libacars-2/)
    set(ACARS_LIBRARY_DIRS ${CMAKE_BINARY_DIR}/libacars/lib)
	set(ACARS_LIBRARIES ${ACARS_LIBRARY_DIRS}/libacars-2.a ${ZLIB_LIBRARIES} )
	list(APPEND dumphfdl_dependencies libacars)

endif()

list(APPEND dumphfdl_extra_libs ${ACARS_LIBRARIES})
list(APPEND dumphfdl_include_dirs ${ACARS_INCLUDE_DIRS})
list(APPEND link_dirs ${ACARS_LIBRARY_DIRS})

pkg_check_modules(CONFIG REQUIRED libconfig++)
# the static library, found through pkg-config so a cross build gets the copy
# belonging to the target instead of one from the build host
list(APPEND dumphfdl_extra_libs "${CONFIG_LIBRARY_DIRS}/libconfig++.a")
list(APPEND dumphfdl_include_dirs ${CONFIG_INCLUDE_DIRS})
list(APPEND link_dirs ${CONFIG_LIBRARY_DIRS})

option(SOAPYSDR "Enable SoapySDR support" OFF)
set(WITH_SOAPYSDR FALSE)

option(ETSY_STATSD "Enable Etsy StatsD support" OFF)
set(WITH_STATSD FALSE)

option(SQLITE "Enable SQLite support for reading aircraft info from
Basestation DB" ON)
set(WITH_SQLITE FALSE)

option(ZMQ "Enable support for ZeroMQ outputs" OFF)
set(WITH_ZMQ FALSE)

option(PROFILING "Enable profiling with gperftools")
set(WITH_PROFILING FALSE)

if(SOAPYSDR)
	message(STATUS "Checking for SoapySDR")
	find_package(SoapySDR NO_MODULE)
	if(SoapySDR_FOUND)
		list(APPEND dumphfdl_extra_sources input-soapysdr.c)
		message(STATUS "  SoapySDR found, ${SoapySDR_INCLUDE_DIRS}, ${SoapySDR_LIBRARIES}")
		list(APPEND dumphfdl_extra_libs ${SoapySDR_LIBRARIES})
		list(APPEND dumphfdl_include_dirs ${SoapySDR_INCLUDE_DIRS})
		set(WITH_SOAPYSDR TRUE)
	else()
		message(STATUS "  SoapySDR not found")
	endif()
endif()

if(ETSY_STATSD)
	find_library(STATSD_FOUND statsdclient)
	if(STATSD_FOUND)
		list(APPEND dumphfdl_extra_sources statsd.c)
		list(APPEND dumphfdl_extra_libs statsdclient)
		set(WITH_STATSD TRUE)
	endif()
endif()

if(SQLITE)
	find_package(SQLite3)
	if (SQLite3_FOUND)
		list(APPEND dumphfdl_extra_libs ${SQLite3_LIBRARIES})
		list(APPEND dumphfdl_include_dirs ${SQLite3_INCLUDE_DIRS})
		set(WITH_SQLITE TRUE)
	endif()
endif()

set(LIBZMQ_VER_MAJOR_MIN 3)
set(LIBZMQ_VER_MINOR_MIN 2)
set(LIBZMQ_VER_PATCH_MIN 0)
set(LIBZMQ_VER_MIN
	"${LIBZMQ_VER_MAJOR_MIN}.${LIBZMQ_VER_MINOR_MIN}.${LIBZMQ_VER_PATCH_MIN}")
if(ZMQ)
	pkg_check_modules(ZMQ libzmq>=${LIBZMQ_VER_MIN})
	if(ZMQ_FOUND)
		list(APPEND dumphfdl_extra_sources output-zmq.c)
		list(APPEND dumphfdl_extra_libs ${ZMQ_LIBRARIES})
		list(APPEND dumphfdl_include_dirs ${ZMQ_INCLUDE_DIRS})
		list(APPEND link_dirs ${ZMQ_LIBRARY_DIRS})
		set(WITH_ZMQ TRUE)
	endif()
endif()

if(PROFILING)
	pkg_check_modules(PROFILING libprofiler)
	if(PROFILING_FOUND)
		list(APPEND dumphfdl_extra_libs ${PROFILING_LIBRARIES})
		list(APPEND dumphfdl_include_dirs ${PROFILING_INCLUDE_DIRS})
		list(APPEND link_dirs ${PROFILING_LIBRARY_DIRS})
		set(WITH_PROFILING TRUE)
	endif()
endif()

message(STATUS "dumphfdl configuration summary:")
message(STATUS "- SDR drivers:")
message(STATUS "  - soapysdr:\t\trequested: ${SOAPYSDR}, enabled: ${WITH_SOAPYSDR}")
message(STATUS "- Other options:")
message(STATUS "  - Etsy StatsD:\t\trequested: ${ETSY_STATSD}, enabled: ${WITH_STATSD}")
message(STATUS "  - SQLite:\t\t\trequested: ${SQLITE}, enabled: ${WITH_SQLITE}")
message(STATUS "  - ZeroMQ:\t\t\trequested: ${ZMQ}, enabled: ${WITH_ZMQ}")
message(STATUS "  - Profiling:\t\trequested: ${PROFILING}, enabled: ${WITH_PROFILING}")
message(STATUS "  - Multithreaded FFT:\t${WITH_FFTW3F_THREADS}")

configure_file(
	"${CMAKE_CURRENT_SOURCE_DIR}/config.h.in"
	"${CMAKE_CURRENT_SOURCE_DIR}/config.h"
	@ONLY
)

add_custom_command(
	OUTPUT ${CMAKE_CURRENT_BINARY_DIR}/version.c
		${CMAKE_CURRENT_BINARY_DIR}/_version.c
	COMMAND ${CMAKE_COMMAND} -DDUMPHFDL_VERSION=${DUMPHFDL_VERSION} -P ${CMAKE_CURRENT_SOURCE_DIR}/version.cmake
)

add_subdirectory (libfec)

add_library (dumphfdl_base OBJECT
	ac_cache.c
	ac_data.c
	acars.c
	block.c
	cache.c
	crc.c
	fastddc.c
	fft.c
	fmtr-basestation.c
	fmtr-json.c
	fmtr-text.c
	globals.c
	hfdl.c
	hfnpdu.c
	input-common.c
	input-file.c
	input-helpers.c
	kvargs.c
	libcsdr.c
	libcsdr_gpl.c
	lpdu.c
	main.c
	metadata.c
	mpdu.c
	options.c
	output-common.c
	output-file.c
	output-tcp.c
	output-udp.c
	pdu.c
	position.c
	spdu.c
	systable.c
	util.c
	${CMAKE_CURRENT_BINARY_DIR}/version.c
	${dumphfdl_extra_sources}
	glib.cpp
)

add_dependencies(dumphfdl_base ${dumphfdl_dependencies})

target_include_directories (dumphfdl_base PUBLIC
	${dumphfdl_include_dirs}
)

# can't do this per target with cmake <3.13
link_directories(${link_dirs})

set(dumphfdl_obj_files
	$<TARGET_OBJECTS:dumphfdl_base>
	$<TARGET_OBJECTS:fec>
)

add_executable (dumphfdl ${dumphfdl_obj_files})

target_link_libraries (dumphfdl
	m
	pthread
	${dumphfdl_extra_libs}
)

install(TARGETS dumphfdl
	RUNTIME DESTINATION bin
)

# --------------------------------------------------------------------------
# Collect sources and includes
# --------------------------------------------------------------------------

if (WIN32)
    file(GLOB sources 
        core/src/*.cpp 
        core/src/WindowSpecific/*.cpp
        tasks/src/*.cpp
    )
    set(includedirs 
        core/include/
        core/include/WindowSpecific/
        tasks/include/
    )
else()
    file(GLOB sources 
        core/src/*.cpp 
        tasks/src/*.cpp
    )
    set(includedirs 
        core/include/
        tasks/include/
    )
endif()

# --------------------------------------------------------------------------
# Target
# --------------------------------------------------------------------------

add_library(processlib ${sources})
target_include_directories(processlib
    PUBLIC
        ${includedirs}
)

limatools_set_library_soversion(processlib "VERSION")

# --------------------------------------------------------------------------
# Compile definitions
# --------------------------------------------------------------------------

file(READ "${CMAKE_CURRENT_SOURCE_DIR}/VERSION" PROCESSLIB_VERSION_RAW)
string(STRIP "${PROCESSLIB_VERSION_RAW}" PROCESSLIB_VERSION)

target_compile_definitions(processlib
    PUBLIC
        PROCESSLIB_NAME=Processlib
        PROCESSLIB_VERSION=${PROCESSLIB_VERSION}
        WITHOUT_GSL
)

# Linux : pthread
if (UNIX)
    target_link_libraries(processlib PUBLIC pthread)
endif()

# Windows specific
if (WIN32)
    if (BUILD_SHARED_LIBS)
        target_compile_definitions(processlib
            PRIVATE
                LIBPROCESSLIB_EXPORTS
            PUBLIC
                LIMA_PROCESSLIB_DLL
                _USRDLL
        )
    endif()

    target_compile_definitions(processlib
        PUBLIC
            WIN32_LEAN_AND_MEAN
    )

    if (CMAKE_SIZEOF_VOID_P EQUAL 4)  # x86
        target_compile_definitions(processlib
            PUBLIC
                _WIN32_WINNT=_WIN32_WINNT_WS03     # Windows Server 2003
        )
    else() # x86_64
        target_compile_definitions(processlib
            PUBLIC
                WIN64
                _WIN32_WINNT=_WIN32_WINNT_WIN7
        )
    endif()
endif()

# --------------------------------------------------------------------------
# Install
# --------------------------------------------------------------------------

install(
    TARGETS processlib
    LIBRARY DESTINATION lib
)

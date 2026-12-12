# configure version
configure_file(version.h.in version.h @ONLY)

set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTORCC ON)
set(CMAKE_AUTOUIC ON)

find_package(QT NAMES Qt6 Qt5 REQUIRED COMPONENTS
        Core
        Gui
        Widgets
)
find_package(Qt${QT_VERSION_MAJOR} REQUIRED COMPONENTS
        Core
        Gui
        Widgets
)

get_target_property(QMakeExecutable Qt${QT_VERSION_MAJOR}::qmake IMPORTED_LOCATION)
get_filename_component(QtBinDir "${QMakeExecutable}" DIRECTORY)
find_program(QT_DEPLOY_EXECUTABLE windeployqt macdeployqt HINTS "${QtBinDir}")

message(STATUS "Qt deployment tool: ${QT_DEPLOY_EXECUTABLE}")

set(APP_DESCRIPTION "Qt template application")
set(APP_COPYRIGHT "Copyright 2024-2077 The L Company Ltd.")

set(SRC_FILES MainWindow.cpp MainWindow.h MainWindow.ui)

add_executable(${PROJECT_NAME}
        main.cpp
        resources.qrc
        ${SRC_FILES}
)
target_include_directories(${PROJECT_NAME} PRIVATE "${CMAKE_CURRENT_BINARY_DIR}")

if (WIN32)
    if (MSVC)
        target_compile_options(${PROJECT_NAME} PRIVATE /utf-8)
    endif ()

    # Keep the console in Debug, including with multi-config generators.
    set_target_properties(${PROJECT_NAME} PROPERTIES
        WIN32_EXECUTABLE "$<$<CONFIG:Release>:TRUE>"
    )

    set(WIN_RES_PATH "${CMAKE_CURRENT_SOURCE_DIR}/resources/win")
    set(PRODUCT_ICON "${WIN_RES_PATH}/logo.ico")
    string(REPLACE "." "," RC_VERSION "${PROJECT_VERSION}")
    set(COMPANY_NAME "Qt")
    set(PRODUCT_NAME "Qt template")

    configure_file("${WIN_RES_PATH}/app.rc.in" app.rc @ONLY)
    target_sources(${PROJECT_NAME} PRIVATE "${CMAKE_CURRENT_BINARY_DIR}/app.rc")

elseif (APPLE)
    set(MAC_RES_PATH "${CMAKE_CURRENT_SOURCE_DIR}/resources/mac")
    target_sources(${PROJECT_NAME} PRIVATE "${MAC_RES_PATH}/logo.icns")
    set_target_properties(${PROJECT_NAME} PROPERTIES MACOSX_BUNDLE TRUE)

    # Add icon to Mac bundle Resources dir
    set_source_files_properties(${MAC_RES_PATH}/logo.icns PROPERTIES MACOSX_PACKAGE_LOCATION "Resources")

    set_target_properties(${PROJECT_NAME} PROPERTIES
            MACOSX_BUNDLE_EXECUTABLE_NAME "${PROJECT_NAME}"
            MACOSX_BUNDLE_ICON_FILE "logo.icns"
            MACOSX_BUNDLE_GUI_IDENTIFIER "com.template.example"
            MACOSX_BUNDLE_INFO_STRING ${APP_DESCRIPTION}
            MACOSX_BUNDLE_BUNDLE_VERSION "${PROJECT_VERSION_MAJOR}.${PROJECT_VERSION_MINOR}.${PROJECT_VERSION_PATCH}"
            MACOSX_BUNDLE_SHORT_VERSION_STRING "${PROJECT_VERSION_MAJOR}.${PROJECT_VERSION_MINOR}.${PROJECT_VERSION_PATCH}"
            MACOSX_BUNDLE_COPYRIGHT ${APP_COPYRIGHT}
            MACOSX_BUNDLE_INFO_PLIST ${MAC_RES_PATH}/Info.plist.in)
elseif (UNIX)
    configure_file(resources/linux/QtProjectTemplate.desktop.in "${PROJECT_NAME}.desktop" @ONLY)
endif ()

target_link_libraries(${PROJECT_NAME}
        Qt${QT_VERSION_MAJOR}::Core
        Qt${QT_VERSION_MAJOR}::Gui
        Qt${QT_VERSION_MAJOR}::Widgets
)

if (WIN32)
    add_custom_command(TARGET ${PROJECT_NAME}
            POST_BUILD
            # Deploy the Qt Application
            COMMAND ${QT_DEPLOY_EXECUTABLE}
            # --no-translations
            "$<TARGET_FILE:${PROJECT_NAME}>"
    )
elseif (APPLE)
    add_custom_command(TARGET ${PROJECT_NAME}
            POST_BUILD
            COMMAND ${QT_DEPLOY_EXECUTABLE}
            "$<TARGET_BUNDLE_DIR:${PROJECT_NAME}>"
            # -dmg
    )
endif ()
# ---------------------------------------------------------------------------
# Frontend2 Author:   jongough aka. Jon Gough Copyright: License:  wxWidgets
# License
# ---------------------------------------------------------------------------
# - Copyright (C)  by Jon Gough                            *
# - License:     GPLv3+
# - This program is free software; you can redistribute it and/or modify  *
# - it under the terms of the GNU General Public License as published by  *
# - the Free Software Foundation; either version 2 of the License, or     *
# - (at your option) any later version.                                   *
# - *
# - This program is distributed in the hope that it will be useful,       *
# - but WITHOUT ANY WARRANTY; without even the implied warranty of        *
# - MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the         *
# - GNU General Public License for more details.                          *
# - *
# - You should have received a copy of the GNU General Public License     *
# - along with this program; if not, write to the                         *
# - xxxxxxxxxxxxxxxxxxxxxxxxxxxxxx,                                       *
# - xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx                                       *
# -----------------------------------------------------------------------------
# Frontend2 Author: Jon Gough Testplugin(TP) v1.0.365.0 24/10/2026 DD/MM/YYYY
# format buildCI:yes useODAPI:yes validateJSON:yes
# ---------------------------------------------------------------------------
# -- When changing this file do NOT change the order of the sections.    -- ##
# -- Make changes only between the section blocks identified             -- ##
# -- The whole configuration process relies on this sequence for success.-- ##
#
# -- Modify section below to include all the details for your plugin.    -- ##

set(CMLOC "CMakeLists: ")

# define minimum cmake version
cmake_minimum_required(VERSION 3.15)
if(COMMAND cmake_policy)
  if (POLICY CMP0043)
    cmake_policy(SET CMP0043 NEW)
  endif (POLICY CMP0043)
  cmake_policy(SET CMP0048 NEW)
  if (POLICY CMP0068)
    cmake_policy(SET CMP0068 NEW)
  endif (POLICY CMP0068)
  if (POLICY CMP0076)
    cmake_policy(SET CMP0076 NEW)
  endif (POLICY CMP0076)
  if (POLICY CMP0077)
    cmake_policy(SET CMP0077 NEW)
  endif (POLICY CMP0077)
  if (POLICY CMP0079)
    cmake_policy(SET CMP0079 NEW)
  endif (POLICY CMP0079)
  if (POLICY CMP0175)
    cmake_policy(SET CMP0175 NEW)
  endif (POLICY CMP0175)
  if (POLICY CMP0177)
    cmake_policy(SET CMP0177 NEW)
  endif (POLICY CMP0177)
endif (COMMAND cmake_policy)

# set for vscode/vscodium
set(CMAKE_BUILD_WITH_INSTALL_RPATH ON)

# define plugin name, owner and versions
set(VERBOSE_NAME "TwoCan_Plugin")
set(COMMON_NAME "TwoCan Plugin")
set(TITLE_NAME "TWOCANPLUGIN")
set(PACKAGE_CONTACT "twocanplugin@hotmail.com")
set(PACKAGE "twocan_plugin")
set(SHORT_DESCRIPTION "TwoCan Plugin, integrates OpenCPN with NMEA 2000 networks")
set(LONG_DESCRIPTION "TwoCan Plugin, integrates OpenCPN with NMEA 2000 networks by converting NMEA 2000 messages to NMEA 183 sentences for use by OpenCPN") 

set(VERSION_MAJOR "2")
set(VERSION_MINOR "5")
set(VERSION_PATCH "0")
set(VERSION_TWEAK "0")
set(VERSION_DATE "02/11/2026") # DD/MM/YYYY format
set(OCPN_MIN_VERSION "ov58")

set(OCPN_API_VERSION_MAJOR "1")
set(OCPN_API_VERSION_MINOR "20")

set(WX_VER "32")
set(WX_VER_PATCH "8")

set(TP_COMMENT "  * Release using CI")

set(PARENT "opencpn")

# Use to set up a local webserver with git installed. Default is github.com.
# Now set in PluginSetup.cmake set(GIT_REPOSITORY_SERVER "github.com")


# Specifies Cloudsmith upload repository suffix for each catalog
set(PROD "prod") # Standard Repos
set(BETA "beta") # Standard Repos
set(ALPHA "alpha") # Standard Repos

# Set if  Cloudsmith Base Repository name does not match your Git Repository
# name. set(CLOUDSMITH_BASE_REPOSITORY "${GIT_REPOSITORY_NAME}")
set(CLOUDSMITH_BASE_REPOSITORY "twocanplugin")

# Set the following to use OpenCPN cloudsmith repositories instead of own
# repositories
set(CLOUDSMITH_USER "steven-adler")

set(XML_INFO_URL "https://opencpn.org/wiki/dokuwiki/doku.php?id=opencpn:opencpn_user_manual:plugins:other:twocan_pi")
set(XML_SUMMARY ${SHORT_DESCRIPTION})
set(XML_DESCRIPTION ${LONG_DESCRIPTION})

# ----- Modify section above to include all the details for your plugin
#
# ----- Modify section below if there are special requirements for the plugin
#

option(PLUGIN_USE_SVG "Use SVG graphics" ON)

set(CMAKE_CXX_STANDARD 11)

# Use local version of GLU library requires libs/glu directory
set(USE_LOCAL_GLU FALSE)
# Prefer libGL.so to libOpenGL.so, see CMP0072
set(OpenGL_GL_PREFERENCE "LEGACY") # not operational

option(USE_GL "Enable OpenGL support" ON)
message(STATUS "${CMLOC}USE_GL: ${USE_GL}")

if ("${CMAKE_BUILD_TYPE}" STREQUAL "")
  set(CMAKE_BUILD_TYPE
      "Release"
      CACHE STRING "Choose the type of build" FORCE
  )
endif ("${CMAKE_BUILD_TYPE}" STREQUAL "")
set_property(
  CACHE CMAKE_BUILD_TYPE PROPERTY STRINGS "" "Debug" "Release" "RelWithDebInfo"
                                  "MinSizeRel"
)
message(STATUS "${CMLOC}Build type: ${CMAKE_BUILD_TYPE}")

# ----- Statements below used to setup standard variables required by the CMAKE
# ----- process -- Do not remove --

project(${PACKAGE})

set(CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/cmake")

# ========================================================

include("PluginSetup")

# ========================================================
# ----- Above sets up standard variables required by CMAKE - Do not remove

# ----- Modify section below if there are special requirements for the plugin

set(CMAKE_VERBOSE_MAKEFILE "Activate verbose mode for make files" ON)

option(Plugin_CXX11 "Use c++11" OFF)

# ----- Modify section above if there are special requirements for the plugin

# ----- Do not change next section - needed to configure build process
# ===========================================================

include("PluginConfigure")

# ===========================================================
# ----- Do not change section above - needed to configure build process

# ----- Change below to match project requirements for source, headers, etc.

add_definitions(-DUSE_S57)

# ---- Section Below - Add your project SET(SRCS and SET(HDRS  etc..

SET(SOURCES src/twocanerror.cpp
            src/twocandevice.cpp
            src/twocanplugin.cpp
            src/twocansettings.cpp
            src/twocansettingsbase.cpp
            src/twocanutils.cpp
            src/twocanicons.cpp
            src/twocanencoder.cpp
            src/twocanautopilot.cpp
            src/twocanais.cpp
            src/twocanmedia.cpp
            src/twocanactisense.cpp)

SET(HEADERS inc/twocanerror.h
            inc/twocandevice.h
            inc/twocanplugin.h
            inc/twocansettings.h
            inc/twocansettingsbase.h
            inc/twocanutils.h
            inc/twocanicons.h
            inc/twocanencoder.h
            inc/twocanautopilot.h
            inc/twocanais.h
            inc/twocanmedia.h
            inc/twocanactisense.h)

SET(NMEA183_SRC nmea183/src/apb.cpp
            nmea183/src/bod.cpp
            nmea183/src/bwr.cpp
            nmea183/src/dbt.cpp
            nmea183/src/dpt.cpp
            nmea183/src/dsc.cpp
            nmea183/src/dse.cpp
            nmea183/src/expid.cpp
            nmea183/src/gga.cpp
            nmea183/src/gll.cpp
            nmea183/src/gpwpl.cpp
            nmea183/src/gsv.cpp
            nmea183/src/hdg.cpp
            nmea183/src/hdm.cpp
            nmea183/src/hdt.cpp
            nmea183/src/hexvalue.cpp
            nmea183/src/lat.cpp
            nmea183/src/latlong.cpp
            nmea183/src/long.cpp
            nmea183/src/mob.cpp
            nmea183/src/mtw.cpp
            nmea183/src/mwv.cpp
            nmea183/src/nmea0183.cpp
            nmea183/src/response.cpp
            nmea183/src/rmb.cpp
            nmea183/src/rmc.cpp
            nmea183/src/rot.cpp
            nmea183/src/rpm.cpp
            nmea183/src/rsa.cpp
            nmea183/src/rte.cpp
            nmea183/src/sentence.cpp
            nmea183/src/talkerid.cpp
            nmea183/src/vdm.cpp
            nmea183/src/vdr.cpp
            nmea183/src/vhw.cpp
            nmea183/src/vlw.cpp
            nmea183/src/vtg.cpp
            nmea183/src/vwr.cpp
            nmea183/src/wcv.cpp
            nmea183/src/wpl.cpp
            nmea183/src/xdr.cpp
            nmea183/src/xte.cpp
            nmea183/src/zda.cpp)

SET(NMEA183_INC nmea183/inc/apb.hpp
            nmea183/inc/bod.hpp
            nmea183/inc/bwr.hpp
            nmea183/inc/dbt.hpp
            nmea183/inc/dpt.hpp
            nmea183/inc/dsc.hpp
            nmea183/inc/dse.hpp
            nmea183/inc/gga.hpp
            nmea183/inc/gll.hpp
            nmea183/inc/gpwpl.hpp
            nmea183/inc/gsv.hpp
            nmea183/inc/hdg.hpp
            nmea183/inc/hdm.hpp
            nmea183/inc/hdt.hpp
            nmea183/inc/latlong.hpp
            nmea183/inc/mob.hpp
            nmea183/inc/mtw.hpp
            nmea183/inc/mwv.hpp
            nmea183/inc/nmea0183.h
            nmea183/inc/nmea0183.hpp
            nmea183/inc/response.hpp
            nmea183/inc/rmb.hpp
            nmea183/inc/rmc.hpp
            nmea183/inc/rot.hpp
            nmea183/inc/rpm.hpp
            nmea183/inc/rsa.hpp
            nmea183/inc/rte.hpp
            nmea183/inc/satinfo.h
            nmea183/inc/sentence.hpp
            nmea183/inc/vdm.hpp
            nmea183/inc/vdr.hpp
            nmea183/inc/vhw.hpp
            nmea183/inc/vlw.hpp
            nmea183/inc/vtg.hpp
            nmea183/inc/vwr.hpp
            nmea183/inc/wcv.hpp
            nmea183/inc/wpl.hpp
            nmea183/inc/xdr.hpp
            nmea183/inc/xte.hpp
            nmea183/inc/zda.hpp)

IF(UNIX AND NOT APPLE)

    LIST(APPEND SOURCES 
	src/twocansocket.cpp
        src/twocanlogreader.cpp
        src/twocaninterface.cpp
        src/twocanpcap.cpp)

    LIST(APPEND HEADERS
        inc/twocansocket.h
        inc/twocanlogreader.h
        inc/twocaninterface.h
        inc/twocanpcap.h)

ENDIF(UNIX AND NOT APPLE)

IF(APPLE)

    LIST(APPEND SOURCES 
        src/twocanlogreader.cpp
        src/twocanmacserial.cpp
        src/twocanmactoucan.cpp
        src/twocanmackvaser.cpp
        src/twocaninterface.cpp
        src/twocanpcap.cpp)

    LIST(APPEND HEADERS
        inc/twocanlogreader.h
        inc/twocanmacserial.h
        inc/twocanmactoucan.h
        inc/twocanmackvaser.h
        inc/twocaninterface.h
        inc/twocanpcap.h)

    # For Rusoku Toucan & Kvaser interfaces, The MacCan Rusoku & Kvaser headers have been manually copied to this location
    # refer to ci/circleci-build-macos.sh under the Rusoku & Kvaser sections
    SET(MACCAN_HEADER "/usr/local/include")
    INCLUDE_DIRECTORIES(AFTER ${MACCAN_HEADER})

ENDIF(APPLE)


add_definitions(-DPLUGIN_USE_SVG)

# ----- Section above - Add your project SET(SRCS and SET(HDRS  etc.

# ----- If using JSON validation in plugin section below is needed

# ----- If using JSON validation in plugin section above is needed

# =============================================================
# Change as required to collect all the set( headers and SRCS This add_library
# can be used in conditionals below.
# =============================================================

set(SRC ${SOURCES} ${HEADERS} ${NMEA183_SRC} ${NMEA183_INC})

# =============================================================
# Modify/configure 'Include' Directories below for the Plugin
# =============================================================

include_directories(BEFORE ${PROJECT_SOURCE_DIR}/inc)
include_directories(BEFORE ${PROJECT_SOURCE_DIR}/nmea183/inc)

# Change target_sources to match your project needs.
# ==============================================================

target_sources(${PACKAGE_NAME} PUBLIC ${SRC})

# ==============================================================

if (NOT OCPN_FLATPAK_CONFIG)
  # Build environment not available when flatpak is being configured so
  # following statements will not work
  message(STATUS "${CMLOC}Adding target link libraries to ${PACKAGE_NAME}")

  if (WIN32)
    add_subdirectory(opencpn-libs/WindowsHeaders)
    target_link_libraries(${PACKAGE_NAME} windows::headers)
	target_link_libraries(${PACKAGE_NAME} iphlpapi)
  endif (WIN32)

  add_subdirectory(opencpn-libs/api-${OCPN_API_VERSION_MINOR})
  target_link_libraries(${PACKAGE_NAME} ocpn::api)

  add_subdirectory(opencpn-libs/wxJSON)
  target_link_libraries(${PACKAGE_NAME} ocpn::wxjson)

endif (NOT OCPN_FLATPAK_CONFIG)

add_definitions(-DTIXML_USE_STL)

#
# ----- If using JSON validation section below is needed
#

# ------- Change below to match project requirements

# Needed for android builds

# TwoCan requires this for Mac

IF(APPLE)
    # use runtime paths
    set(CMAKE_MACOSX_RPATH TRUE)
    
    # Refer to ci/circleci_build-macos.sh as we build the Toucan & Kvaser library and copy the dylib to data/drivers
    # That script also creates a symbolic link, which is used both for the dynamic linking  and also for creating the correct 
    # runtime path. Note that using a symbolic link isolates the plugin from any version changes to the Rusolu & Kvaser libraries 

    FIND_LIBRARY(RUSOKU_LIBRARY
    NAMES libTouCAN.0.2.3.dylib
    PATHS usr/local/lib
    )

    FIND_LIBRARY(KVASER_LIBRARY
    NAMES libKvaserCAN.0.2.1.dylib
    PATHS usr/local/lib
    )

    TARGET_LINK_LIBRARIES(${PACKAGE_NAME} ${RUSOKU_LIBRARY} ${KVASER_LIBRARY})

    # As we install the Rusoku library in the plugin's data/drivers directory we need to "patch" the dylib  with the correct runtime paths.
    ADD_CUSTOM_COMMAND( POST_BUILD
        TARGET ${PACKAGE_NAME}
        # Add the drivers directory as a runtime path to the plugin 
        COMMAND install_name_tool -add_rpath "@loader_path/./../SharedSupport/plugins/${PACKAGE_NAME}/data/drivers" "lib${PACKAGE_NAME}.dylib"
        # Add the runtime path to the symbolic link for the Rusoku library
        COMMAND install_name_tool -change libTouCAN.0.2.3.dylib @rpath/libTouCAN.0.2.3.dylib lib${PACKAGE_NAME}.dylib
    )
    
    # Similarly we add the runtime path to the symbolic link for the Kvaser library 
    ADD_CUSTOM_COMMAND( POST_BUILD
        TARGET ${PACKAGE_NAME} 
        COMMAND install_name_tool -change libKvaserCAN.0.2.1.dylib @rpath/libKvaserCAN.0.2.1.dylib lib${PACKAGE_NAME}.dylib
    )

ENDIF(APPLE)

# Needed for all builds Do not change - needed to build app
# ===============================================================

include("PluginInstall")
include("PluginLocalization")
include("PluginPackage")

# ================================================================
# ----- Do not change section above - needed to configure build process

message(STATUS "${CMLOC}include directories: ")
get_property(
  dirs
  DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}
  PROPERTY INCLUDE_DIRECTORIES
)
foreach (dir ${dirs})
  message(STATUS "${CMLOC}dir='${dir}'")
endforeach ()

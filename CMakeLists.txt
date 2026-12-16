# =-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=
# MSXDasm
# Copyright (C) 1999-2026 Eduardo Aguiar
#
# This program is free software; you can redistribute it and/or modify it
# under the terms of the GNU General Public License as published by the
# Free Software Foundation; either version 2, or (at your option) any later
# version.
#
# This program is distributed in the hope that it will be useful, but
# WITHOUT ANY WARRANTY; without even the implied warranty of
# MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the GNU General
# Public License for more details.
#
# You should have received a copy of the GNU General Public License
# along with this program. If not, see <http://www.gnu.org/licenses/>.
# =-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=
cmake_minimum_required(VERSION 3.20.0)

project(
    msxdasm
    VERSION 3.0
    DESCRIPTION "MSX disassembler"
    HOMEPAGE_URL "https://www.github.com/eduardoaguiar-oss/msxdasm"
    LANGUAGES CXX
)

# ---- Msxdasm ----

# add_compile_options(-Wall -Wextra -Wpedantic)
add_executable(msxdasm msxdasm.cpp cartridge.cpp symbol_table.cpp navigator.cpp disassembler.cpp)
target_compile_features(msxdasm PRIVATE cxx_std_17)
target_compile_options(msxdasm PRIVATE -Wall -Wextra -Wpedantic)

# ---- Package definition ----

include(InstallRequiredSystemLibraries)
set(CPACK_SOURCE_GENERATOR "TXZ;ZIP")
set(CPACK_SOURCE_PACKAGE_FILE_NAME "${PROJECT_NAME}-${PROJECT_VERSION}")
set(CPACK_SOURCE_IGNORE_FILES "/build/;/.git/;/.vscode/;/.gitignore/;todo.txt")
include(CPack)

# Install target
install(TARGETS msxdasm DESTINATION bin)

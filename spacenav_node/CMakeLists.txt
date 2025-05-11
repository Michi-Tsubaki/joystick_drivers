cmake_minimum_required(VERSION 2.8.3)
project(spacenav_node)

# CMake 2.8 互換性を確保
if(COMMAND cmake_policy)
  # 新しいバージョンのCMakeでも警告を出さないように
  cmake_policy(SET CMP0003 NEW)
endif()

# 依存パッケージを見つける
find_package(catkin REQUIRED COMPONENTS
  roscpp
  geometry_msgs
  sensor_msgs
)

# システムの依存関係
# libspnav-dev パッケージが必要です
find_package(PkgConfig REQUIRED)
pkg_check_modules(SPNAV REQUIRED spnav)

# カーネルでCMake 2.8互換の方法でライブラリとインクルードディレクトリを設定
include_directories(
  ${catkin_INCLUDE_DIRS}
  ${SPNAV_INCLUDE_DIRS}
)

# catkinマクロを実行（ROS用）
catkin_package(
  CATKIN_DEPENDS roscpp geometry_msgs sensor_msgs
)

# ノードを追加（実行可能ファイル）
add_executable(spacenav_node src/spacenav_node.cpp)

# 古いバージョンのCMakeでは、target_link_librariesの順序が重要
target_link_libraries(spacenav_node
  ${catkin_LIBRARIES}
  ${SPNAV_LIBRARIES}
)

# インストールルール
install(TARGETS spacenav_node
  RUNTIME DESTINATION ${CATKIN_PACKAGE_BIN_DESTINATION}
)

# launchファイルのインストール
install(DIRECTORY launch/
  DESTINATION ${CATKIN_PACKAGE_SHARE_DESTINATION}/launch
)

# パッケージxmlが正しいことを確認
# CMake 2.8には必須ではないが、ROSパッケージのために必要
if(EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/package.xml")
  # OKです
else()
  message(WARNING "package.xml not found - this is required for a ROS package")
endif()
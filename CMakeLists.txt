project(imgui-node-editor)

add_library(imgui-node-editor STATIC)

target_include_directories(imgui-node-editor
  PUBLIC
    "${CMAKE_CURRENT_SOURCE_DIR}"
)

target_sources(imgui-node-editor
  PUBLIC
    crude_json.h
    imgui_bezier_math.h
    imgui_canvas.h
    imgui_extra_math.h
    imgui_node_editor_internal.h
    imgui_node_editor.h
  PRIVATE
    crude_json.cpp
    imgui_bezier_math.inl
    imgui_canvas.cpp
    imgui_extra_math.inl
    imgui_node_editor_api.cpp
    imgui_node_editor_internal.inl
    imgui_node_editor.cpp
)

target_link_libraries(imgui-node-editor
  PUBLIC
    third-party::imgui
)


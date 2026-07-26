---
{
    "title": "Markdown parsing test",
        "description": "This is a test description",
        "author": "Peter Andersson",
        "canonical_url": "https://example.com/blog/parsing-markdown-safely-in-odin",
        "og_image_url": "https://www.google.com/imgres?q=markdown%20image&imgurl=https%3A%2F%2Fcdn.commonmark.org%2Fuploads%2Fdefault%2Foriginal%2F2X%2F3%2F366f3614de6996d79a131fdf9b41ed7d65cfe181.png&imgrefurl=https%3A%2F%2Ftalk.commonmark.org%2Ft%2Fthe-markdown-logo%2F14&docid=mkJt4_hNZjto1M&tbnid=FeKKYMLO5Ky44M&vet=12ahUKEwjh3KL9gfGVAxV4TVUIHcl_I54QnPAOegQIMRAA..i&w=1664&h=1024&hcb=2&ved=2ahUKEwjh3KL9gfGVAxV4TVUIHcl_I54QnPAOegQIMRAA",
        "published_time": "2026-07-26", "modified_time": "2026-07-26"
}
---

# This is a markdown file
Now im writing some markdown

## Some example odin

Underneath you can see some example odin code which is rendered.

```odin
package main

import "core:fmt"

main :: proc () {
    fmt.println("Hellope world!")
}
```

In addition to rendering odin it can also render other languages such as cmake.
$x^2 + y^2 = z^2$

$$\int_{-\infty}^{\infty} e^{-x^2} \, dx = \sqrt{\pi}$$

$$
\begin{equation}
E = mc^2
\end{equation}
$$

*CMakeLists.txt*
```cmake
file(DOWNLOAD
        https://github.com/cpm-cmake/CPM.cmake/releases/download/v0.43.1/get_cpm.cmake
        ${CMAKE_BINARY_DIR}/cmake/get_cpm.cmake
        SHOW_PROGRESS
)
include(${CMAKE_BINARY_DIR}/cmake/get_cpm.cmake)

##~ Dependencies
CPMAddPackage(
        NAME glm
        GITHUB_REPOSITORY g-truc/glm
        GIT_TAG 1.0.3
)

CPMAddPackage(
        NAME imgui
        GITHUB_REPOSITORY ocornut/imgui
        GIT_TAG v1.92.8
)
if (imgui_ADDED)
    add_library(imgui STATIC
            "${imgui_SOURCE_DIR}/imgui.cpp"
            "${imgui_SOURCE_DIR}/imgui_draw.cpp"
            "${imgui_SOURCE_DIR}/imgui_demo.cpp"
            "${imgui_SOURCE_DIR}/imgui_tables.cpp"
            "${imgui_SOURCE_DIR}/imgui_widgets.cpp"

            "${imgui_SOURCE_DIR}/backends/imgui_impl_glfw.cpp"
            "${imgui_SOURCE_DIR}/backends/imgui_impl_vulkan.cpp"
    )

    target_include_directories(imgui PUBLIC
            "${imgui_SOURCE_DIR}"
            "${imgui_SOURCE_DIR}/backends"
    )

    target_compile_definitions(imgui PRIVATE IMGUI_DEFINE_MATH_OPERATORS)

    target_link_libraries(imgui PRIVATE glfw vulkan)
endif ()

CPMAddPackage(
        NAME stb
        GITHUB_REPOSITORY nothings/stb
        GIT_TAG master
        DOWNLOAD_ONLY YES
)

if (stb_ADDED)
    add_library(stb INTERFACE)
    target_include_directories(stb INTERFACE
            "${stb_SOURCE_DIR}"
    )
endif ()
CPMAddPackage(
        NAME tinyobjloader
        GITHUB_REPOSITORY tinyobjloader/tinyobjloader
        VERSION 1.0.6
        DOWNLOAD_ONLY YES
)

if (tinyobjloader_ADDED)
    add_library(tinyobjloader INTERFACE)
    target_include_directories(tinyobjloader INTERFACE
            "${tinyobjloader_SOURCE_DIR}"
    )
endif ()

```

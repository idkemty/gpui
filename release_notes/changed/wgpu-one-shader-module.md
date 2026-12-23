gpui_renderer_wgpu: Parse the shader source once in a frame with subpixel text
instead of twice, so a window draws its first frame with less work.

## Graphics APIs

| Graphics API  | Built-in                        | HDRP                            | URP                             |
|---------------|---------------------------------|---------------------------------|---------------------------------|
| DirectX 11    | :heavy_check_mark: Compatible   | :heavy_check_mark: Compatible   | :heavy_check_mark: Compatible   |
| DirectX 12    | :heavy_check_mark: Compatible   | :heavy_check_mark: Compatible   | :heavy_check_mark: Compatible   |
| Vulkan        | :heavy_check_mark: Compatible   | :heavy_check_mark: Compatible   | :heavy_check_mark: Compatible   |
| OpenGL Core   | :heavy_check_mark: Compatible   | :warning: Invalid               | :heavy_check_mark: Compatible   |
| OpenGLES2     | :x: Incompatible                | :warning: Invalid               | :x: Incompatible                |
| OpenGLES3     | :heavy_check_mark: Compatible   | :warning: Invalid               | :heavy_check_mark: Compatible   |
| Metal         | :wavy_dash: To Be Tested        | :wavy_dash: To Be Tested        | :wavy_dash: To Be Tested        |

Note: Support for OpenGLES2 is currently **NOT** planned.

If the shader doesn't work for a compatible combination try to reimport the shader file first!
When the issue persists contact me or [create a bug report](https://github.com/Ikaroon/TMP3D/issues/new?assignees=&labels=&template=bug_report.md&title=) on Github!
# 2020 款 Mercedes-Benz GLC

为游戏 MOD 准备的低面数 2020 款 GLC 模型。

**[下载优化版 · 94.8 MiB](https://github.com/Deepsleep114/glc-2020-for-mod/releases/download/r01/GLC2020-Mod-LOD0-R01.zip)**　·　[高精度原版](https://github.com/Deepsleep114/glc-2020-high-poly)　·　[360° 视频](media/GLC2020-360.mp4)　·　[使用许可](#许可)

![银色 GLC 前侧视图](images/01-front.jpg)

如果你觉得这一版的细节还不够，可以看看我单独发布的 [高精度原版](https://github.com/Deepsleep114/glc-2020-high-poly)。原版约有 252 万个三角面，适合近距离渲染或自行减面。[下载高精度版](https://github.com/Deepsleep114/glc-2020-high-poly/releases/download/v1.0.0/GLC2020-High-Poly.zip)

## 360° 环绕

[![2020 款 GLC 环绕预览](media/GLC2020-turntable.webp)](media/GLC2020-360.mp4)

[下载 1080p 完整视频](https://github.com/Deepsleep114/glc-2020-for-mod/releases/download/r01/GLC2020-360.mp4)　·　12 秒　·　30 帧/秒

## 优化版参数

| 项目 | R01 |
| --- | --- |
| 模型格式 | Blender 5.3.1 工程、FBX 7.4 二进制 |
| 细节级别 | LOD0，单套近景模型 |
| 三角面 | 899,684，较原始高模减少 64.3% |
| 顶点 | 495,820 |
| 分件 | 94 个网格、8 个控制空物体 |
| 材质与 UV | 54 种材质，每个网格 1–5 层 UV |
| 贴图 | 22 张 JPG、11 张 PNG，含 9 张 OpenGL 切线空间法线图 |
| 长 × 宽 × 高 | 约 4,658 × 2,082 × 1,626 mm |
| 轴距 | 约 2,856 mm，按模型轮心测量 |
| 内饰 | 左舵，含仪表台、方向盘、中控、前后排座椅 |
| 可动部件 | 四轮滚动、前轮转向、方向盘旋转轴独立，制动盘与卡钳分件 |

尺寸按模型几何测量，包含后视镜。仪表与中控使用静态贴图，四轮和方向盘的旋转轴已设置。

## 外观与内饰

![左侧轮廓](images/03-side.jpg)

<p>
  <a href="images/02-rear.jpg"><img src="images/02-rear.jpg" width="49%" alt="右后侧车身及车窗反射"></a>
  <a href="images/09-back.jpg"><img src="images/09-back.jpg" width="49%" alt="正后方及左右尾灯"></a>
</p>

![驾驶位、方向盘和仪表](images/04-cockpit.jpg)

![中控台与车门内饰](images/05-interior.jpg)

## 灯组与轮毂

![尾灯灯带、反光片与透明灯区](images/08-taillight.jpg)

<p>
  <a href="images/07-grille.jpg"><img src="images/07-grille.jpg" width="59%" alt="前格栅与大灯"></a>
  <a href="images/06-wheel.jpg"><img src="images/06-wheel.jpg" width="39.3%" alt="轮毂、刹车盘和卡钳"></a>
</p>

图片和视频使用优化版网格在 Blender 中渲染。展示时单独调整了灯罩透光、灯带发光、车漆反射和摄影棚布光。

## 使用

完整解压后，打开 `GLC2020.blend` 或导入 `GLC2020_LOD0.fbx`。保留同级的 `textures/` 文件夹。Blender 中以米为单位，车头朝 −Y，车顶朝 +Z。

[分件表](data/parts.csv) · [材质表](data/materials.csv) · [轴心坐标](data/pivots.json)

两个版本均为非封闭的 CG 模型，不支持直接 3D 打印。仓库仅提供模型素材。需要根据目标游戏另行完成材质转换、动作绑定和导出适配。

## 许可

[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.zh-hans) · 允许非商业使用、修改和分享。请保留署名和许可链接，修改后请注明变更。详见 [许可全文](LICENSE) 和 [署名说明](NOTICE.md)。

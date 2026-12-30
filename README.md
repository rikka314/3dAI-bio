![Bio3D · 人体解剖与植物结构](.github/readme/banner.svg)

**[打开 Bio3D](https://rikka314.github.io/3dAI-bio/)** · [人体解剖](https://rikka314.github.io/3dAI-bio/#collection) · [植物结构](https://rikka314.github.io/3dAI-bio/#plants) · [本地浏览](#本地浏览)

在同一个三维观察窗口里，从人体系统找到单个器官，或把视角转向植物细胞器。打开模型后，拖动旋转、缩放，再对照旁边的观察要点辨认结构。界面可切换中文和英文。

## 选一条观察路线

| 主题 | 从这里开始 | 接着看 |
| --- | --- | --- |
| 循环系统 | [心血管系统](https://rikka314.github.io/3dAI-bio/#cardiovascular-system) | [心脏](https://rikka314.github.io/3dAI-bio/#heart) |
| 呼吸系统 | [呼吸系统全貌](https://rikka314.github.io/3dAI-bio/#respiratory-system) | [双肺](https://rikka314.github.io/3dAI-bio/#lungs) · [肺泡](https://rikka314.github.io/3dAI-bio/#alveoli) |
| 神经系统 | [神经系统全貌](https://rikka314.github.io/3dAI-bio/#nervous-system) | [脑](https://rikka314.github.io/3dAI-bio/#brain) |
| 植物细胞与细胞器 | [叶绿体](https://rikka314.github.io/3dAI-bio/#chloroplast) | [核糖体](https://rikka314.github.io/3dAI-bio/#ribosome) |

打开目录可继续切换模型。想把某个结构分享给同伴，直接复制带有 `#heart` 或 `#chloroplast` 等标识的地址。模型用于结构观察与教学示意。

## 本地浏览

已安装 Python 3 的环境可在仓库根目录启动静态服务器。

```sh
python -m http.server 8000 --bind 127.0.0.1
```

在浏览器中打开[本地页面](http://127.0.0.1:8000/)。模型首次加载需要一些时间，请保留终端窗口，结束时按 Ctrl+C 停止服务。

## 源码入口

- [模型目录与路由](collection-tree.js) 管理分类、系统与单个模型的对应关系。
- [内容与双语文案](content.js) 收录模型信息、观察要点和界面文字。
- [页面逻辑](app.js) 处理页面切换与交互，[三维查看器](viewer.js) 负责模型展示。

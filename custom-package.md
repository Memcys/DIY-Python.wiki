# 安装自定义的包
关于 [Python package](https://docs.python.org/3/tutorial/modules.html#packages) 的打包和安装，详细请参见 [Python Packaging User Guide](https://packaging.python.org/). 本节参考其中的 [Installing Packages](https://packaging.python.org/tutorials/installing-packages/).

**注意**：

本项目提供的包，请安装在**虚拟环境**中。

以下以安装本项目中 `package/` 文件夹对应的包为例。在本项目根目录下查看 `package/` 文件夹树，如下
```bash
$ tree package
package
├── __init__.py
└── tree.py
```
另外，`setup.py` 也在项目根目录下。

安装
----
在项目根目录下，运行
```bash
python setup.py install
```
如果运行结果最后一行显示类似
```
Finished processing dependencies for package==0.1
```
的提示，则安装成功。

使用
----
在已安装 `package` 的环境中，可以通过
```python
import package
```
导入并使用该包。

文件 `demo/path.ipynb` 给出了一个使用示例。

***
Do It Yourself
--------------
- [ ] 在 `package/` 中添加一个子模块 (`.py` 文件)
- [ ] 重新[安装](https://github.com/Memcys/DIY-Python/wiki/custom-package#安装)包 `package`
- [ ] 在其他的 `Python` 文件中[导入新添加的子模块](https://github.com/Memcys/DIY-Python/wiki/custom-package#使用)
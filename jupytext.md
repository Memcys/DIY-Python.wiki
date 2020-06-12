# Jupytext 使用简介
`python` 文件以 `.py` 为后缀。另一种我们将会经常使用的格式为 `.ipynb` (IPython Notebook).
`.py` 是纯文本格式，便于版本控制。[Jupytext](https://github.com/mwouts/jupytext) 提供一种同步 `.py` 和 `.ipynb` 文件的方案。

安装
----
参见 [管理包和模块](python-setup.md#管理包和模块)。
可通过 `pip` 安装 `jupytext`:
```
pip install jupytext -U
```

安装 `jupytext` 后，初次启动 `jupyterlab` 时将自动提示重建以启用 `jupytext`.


关联文件
-------
可以通过如下命令
```
jupytext --set-formats ipynb,py --sync somefile.ipynb -o whatevername.py
```
将 `.ipynb` 同步转换为 `.py`. 交换位置后，则可以把 `.py` 同步转换为 `.ipynb`.


***
Do It Yourself
--------------
- [ ] 请将  [DIY-Python 项目](https://github.com/Memcys/DIY-Python)示例文件 `demo/randperson.py` 同步转换为 `demo/randperson.ipynb`
# Python 安装与环境搭建参考
Python 2 已经停止维护更新。以下 Python 均指代 Python 3.

下载及安装
---------
如使用 Windows 操作系统，可在 [Python 官网](https://www.python.org/downloads/windows/) 下载安装包。推荐下载最新发布版本。运行安装包安装 Python.

- 一些人（尤其是数据科学领域和机器学习领域的人）可能倾向于安装 [Anaconda](https://www.anaconda.com/) 或 Miniconda, 而非直接安装 Python. 我认为，本项目没有必要安装这两个发行版。
- Ana-/Mini-conda 可使用 `conda` 进行包管理（也可使用 `pip`）。这里不作讨论。

Linux/GNU 操作系统可使用包管理器安装最新版 Python.

安装后请运行 Python. 推荐用命令行 (Windows 端有 cmd, PowerShell 和 WSL/WSL2) 运行 Python.
```
python      # 或 python3
```
以上命令进入 Python 交互模式。并可看到类似
```
Python 3.8.3 (default, Feb 26 2020, 00:00:00) 
[GCC 9.3.1 20200408 (Red Hat 9.3.1-2)] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>>
```
的 4 行信息。最后一行的 `>>>` 为默认的命令提示符（可替换为其他符号）。任何 Python 交互指令可在命令提示符后输入。

- 注意，目前一些操作系统中，`python` 指代 `python2`, 另一些指代 `python3`. 前一种情况，请用 `python3` 代替 `python`.

交互模式下，输入
```
quit()
```
或快捷键 `Ctrl + D` 退出交互模式。

以下操作均基于命令行。


搭建虚拟环境
----------
[虚拟环境](https://docs.python.org/3/tutorial/venv.html) 用于独立管理非标准库中的包和模块。可以为每个项目单独建立一个虚拟环境。推荐使用虚拟环境。

命令行输入
```
python -m venv /path/to/wherever/you/like
```
在指定的文件夹下建立一个虚拟环境。

- 目前 Win10 路径中的 `/` 和 `\` 均可使用。

每次使用虚拟环境前，需**激活**虚拟环境；参见 https://docs.python.org/3/tutorial/venv.html#creating-virtual-environments。

- Unix 或 MacOS 中命令行输入：
    ```
    source /path/to/last/directory/bin/activate
    ```
- Windows 中在命令行输入：
    ```
    \path\to\last\directory\Scripts\activate.bat
    ```
随后可以通过
```
deactivate
```
退出虚拟环境。


管理包和模块
-----------
首次激活虚拟环境后，通过输入
```
pip install -U pip  # 或 pip3
```
更新 `pip`. 下载速度可能比较慢。可以寻找合适的下载镜像，如[清华大学开源镜像提供的 `PyPI` 源](https://mirrors.tuna.tsinghua.edu.cn/help/pypi/)：
```
pip install -i https://pypi.tuna.tsinghua.edu.cn/simple pip -U
```
并设置默认下载地址
```
pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple
```
通过
```
pip help
```
可以查看 `pip` 命令用法。常用的有
```
pip install some-package
pip search some-package
pip uninstall some-package
```
等。`-U` 或 `--upgrade` 表示升级；安装时也可以添加该选项。

通过
```
pip list --outdated
```
可以查看有更新的包。

[一条 issue](https://github.com/pypa/pip/issues/3819)中展示了更新所有可更新包的多种可能的命令。

**注意**：除非使用**虚拟环境**，否则不建议更新所有包，尤其是在 *nix 系统中。


***
Do It Yourself
--------------
- [ ] 请安装 `numpy`, `jupyterlab` (`ipython` 作为 `jupyterlab` 的依赖项也将被安装)
    - `ipython` 提供更完善易用的交互模式
    - [JupyterLab](https://jupyterlab.readthedocs.io/en/stable/) 在网页端运行 `.py`, `.ipynb` 和 `.md` 等
- [ ] \(optional)
    ```
    jupyter lab /path/to/directory/or/file  # 或 jupyter-lab
    ```
    将打开一个网页。请用 `jupyterlab` 打开并运行 [DIY-Python 项目](https://github.com/Memcys/DIY-Python)示例文件 `demo/randperson.ipynb` （请首先将 `.py` 转换为 `.ipynb`. 可参考 [jupytext 使用简介](jupytext.md#Do-It-Yourself)）
- [ ] \(optional) 上述示例文件运行最后一块代码报错。请修改函数 `f`, 使得正常运行而不报错
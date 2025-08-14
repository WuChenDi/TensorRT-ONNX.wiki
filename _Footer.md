common commands

```bash
python3 -m venv venv
```

```bash
station :: other/cd/TensorRT-ONNX ‹main› » python3 -m venv venv
The virtual environment was not created successfully because ensurepip is not
available.  On Debian/Ubuntu systems, you need to install the python3-venv
package using the following command.

    apt install python3.10-venv

You may need to use sudo with that command.  After installing the python3-venv
package, recreate your virtual environment.

Failing command: /app/other/cd/TensorRT-ONNX/venv/bin/python3
```

尝试创建 Python 虚拟环境（`venv`）时遇到了问题，原因是系统中缺少 `ensurepip` 模块，导致无法创建虚拟环境。

具体问题是在 Debian 或 Ubuntu 系统上，创建 Python 虚拟环境时需要安装 `python3-venv` 包。`ensurepip` 是用来确保 Python 安装时能够自动安装 `pip` 的工具，但如果 `python3-venv` 包没有安装，就会导致这个错误。

### 解决步骤：
1. 通过以下命令安装 `python3-venv` 包：
   ```bash
   sudo apt update
   sudo apt install python3.10-venv
   ```
   这里的 `python3.10-venv` 是针对 Python 3.10 版本的。如果你使用的是其他版本的 Python，请相应调整版本号。

2. 安装完成后，再次运行你的 `python3 -m venv venv` 命令来创建虚拟环境。

```bash
# 启动
source venv/bin/activate  # Windows 用 . ./venv/Scripts/activate

# 退出 Python 虚拟环境
deactivate

python3 -m venv venv
source venv/bin/activate

# 使用国内镜像源并增加超时时间

pip3 install --default-timeout=1000 -i https://pypi.tuna.tsinghua.edu.cn/simple -r onnx/requirements.txt

pip3 install -i https://pypi.tuna.tsinghua.edu.cn/simple -r onnx/requirements.txt --timeout 1000

pip3 install -i https://pypi.tuna.tsinghua.edu.cn/simple -r requirements.txt --timeout 1000


pip3 install torchvision && pip3 freeze | grep torchvision >> requirements.txt

pip3 install parser && pip3 freeze | grep torchvision >> requirements.txt


python3 2.export-onnx/3.load_torchvision.py -t resnet -d ./models/


python3 2.export-onnx/3.load_torchvision.py -t resnet

python3 2.export-onnx/3.load_torchvision_zh.py -t resnet

python3 2.export-onnx/3.load_torchvision.py -t mobilenet

# 导出 ResNet50 模型
python3 export_onnx.py -t resnet -d ./output/

# 导出 MobileNetV3 模型
python export_onnx.py -t mobilenet -d ./output/

```
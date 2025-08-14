common commands

```bash

python3 -m venv venv

# 启动
source venv/bin/activate  # Windows 用 . ./venv/Scripts/activate

# 退出 Python 虚拟环境
deactivate


sudo apt update
sudo apt install python3.10-venv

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
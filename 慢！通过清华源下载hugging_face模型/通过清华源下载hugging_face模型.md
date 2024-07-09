## 进入conda虚拟环境后对清华源进行全局下载


`conda activate '虚拟环境的名称'`
`pip install -U huggingface_hub -i https://pypi.tuna.tsinghua.edu.cn/simple/`


![alt text](image.png)


## 设置环境变量（windows）
`set HF_ENDPOINT=https://hf-mirror.com`
![alt text](image-1.png)

## 下载命令
> huggingface-cli download --resume-download openai/clip-vit-large-patch14(网站位置) --local-dir D:\M\clip(保存路径)

![alt text](image-3.png)
通过这个命令自动下载这页的所有文件

`huggingface-cli download --resume-download --local-dir-use-symlinks False openai/clip-vit-large-patch14 --local-dir D:\M\clip`

huggingface-cli download --resume-download Salesforce/blip2-flan-t5-xxl --local-dir D:\M\BLIP2-flan\hugging2

## 注意！下载后修改detect文件路径 具体看：《快！》文档
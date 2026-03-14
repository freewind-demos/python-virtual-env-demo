# Python 虚拟环境

```bash
# 创建虚拟环境
python -m venv myenv

# 激活
source myenv/bin/activate  # Linux/Mac
myenv\Scripts\activate     # Windows

# 安装依赖
pip install requests

# 导出依赖
pip freeze > requirements.txt

# 从文件安装
pip install -r requirements.txt
```

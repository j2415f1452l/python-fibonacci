# python-fibonacci 派森-斐波那契
一个用 Python 实现的斐波那契数列工具库，提供多种生成斐波那契数列的方法，供学习和开发使用。

## ✨ 功能特性
- 支持递归、迭代、动态规划等多种算法实现
- 可生成指定长度的斐波那契数列
- 支持获取数列中第 N 项的值
- 轻量无依赖，开箱即用

## 🚀 快速开始
### 环境要求
- Python 3.6 及以上版本

### 安装方式
```bash
# 克隆仓库到本地
git clone https://github.com/j2415f1452l/python-fibonacci.git
cd python-fibonacci
使用示例
# 导入模块
from fibonacci import generate_sequence, fib_iterative

# 生成前10项斐波那契数列
sequence = generate_sequence(10)
print(sequence)  # 输出: [0, 1, 1, 2, 3, 5, 8, 13, 21, 34]

# 获取第15项斐波那契数
number = fib_iterative(15)
print(number)  # 输出: 610

📚 算法说明
实现方式	时间复杂度	空间复杂度	特点
递归法	O(2ⁿ)	O(n)	代码简洁但效率极低
迭代法	O(n)	O(1)	效率高，适合生成大数项
动态规划	O(n)	O(n)	用空间换时间，适合多次查询

🤝 贡献指南
欢迎提交 Issue 和 Pull Request 来帮助改进这个项目！
📄 许可证
本项目采用 MIT 许可证 - 查看 LICENSE 文件了解详情。

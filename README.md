# 设施表视图的可编辑关联与无损写回

演练数据是合成 JSON 关系表。不同区域可用相同展示地址。设备的内部备注未向编辑视图展示。 起点名称 v1 表示本次读取版本。move 使用地址键，edit 修改指明的地址实体，editVisible 仅带展示字段。提交号用于查询同一组操作。

views 是关系与编辑契约。starting.json 按关系给出初始行。requests.json 的 safe、conflict 和 ambiguous 分别接在 baseline 后独立执行。

visibility 从独立初始状态测试通过 east 入口添加设备。location 是地址键，关联后实际地区须符合入口的筛选条件。

## 本地运行

使用 Node.js 22，无需安装依赖。查看资料清单及文件字节数：

```sh
node inspect-inputs.mjs
```

也可以传入一个资料目录供检查。清单入口检查 UTF-8、空文件和 JSON 外层格式。源码示例可用编辑器查看。

```sh
npm test
```

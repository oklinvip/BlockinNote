# BlockinNote
一款使用 JavaScript 开发的本地知识库管理程序，综合参考Obsidain与Logseq。
数据全部以Markdown文件形式保存在本机，无需上传云端，支持文件链接跳转、文档管理、全文检索。

程序数据库及界面主要分“日记”模块和“笔记”模块。

“日记”模块的任一日记文件分不同block管理，每块（block）可单独设置标签，用户无阻力地分块（block）开始记录，单个块（block）可生成“笔记”模块的Note，删除block不影响已生成的Note。
“笔记”模块用于存放block生成的、文件夹内新建的以及双链创建的Note，任意两个Note之间可以通过双链连接。Note编辑界面明显标注Note的生成方式、链接来源以及链接去向。

A local knowledge base management application built with JavaScript.
All data stored as Markdown files and is locally on your device with no cloud upload required. It supports file link navigation, document management, and full-text search.

The application’s database and interface are primarily divided into two modules: **Journal** and **Notes**.

In the Journal module, each journal file is organized into separate blocks. Each block can be tagged independently, allowing users to start writing incrementally without friction. A single block can be converted into a Note in the Notes module, and deleting the block will not affect the generated Note.
The Notes module stores Notes converted from blocks, newly created within folders, and those created via bidirectional links. Any two Notes can be connected by bidirectional links. The Note editor clearly marks how the Note was created, where incoming links come from, and where outgoing links point to.

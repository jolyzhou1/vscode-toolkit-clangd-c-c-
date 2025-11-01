# vscode-toolkit-clangd-c-c-
tools解压到用户目录/home/xxxx 参考.bashrc修改自己的.bashrc的bear的alias值  把.clangd粘贴到sdk的根目录 此处tools中bear为3.0版本一下用  bear make       /       bear ./build.sh xxxx 进行编译 就能生成compile_commands.json文件给clangd检索  在vscode中clangd设置为使用该tools目录下的clangd 注意clangd和bear都需要设置一下+x权限

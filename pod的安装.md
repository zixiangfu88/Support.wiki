先安装rvm
命令行终端输入
1:
curl -L get.rvm.io | bash -s stable

2:
source ~/.bashrc
3:
source ~/.bash_profile 

4:
rvm -v

rvm安装完成
用rvm 更新 ruby
打开终端。
更新RVM到最新版本（可选）：
1:
rvm get stable

查看可以安装的Ruby版本：
2:
rvm list known
安装最新的Ruby版本：
3:
rvm install ruby-latest
使用新安装的Ruby版本：
4:
rvm use ruby-latest

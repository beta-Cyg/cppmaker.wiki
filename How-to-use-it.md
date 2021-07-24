下载cppmaker之后，运行脚本make.sh，cppaker与fcppmaker就构建完成。
cppmaker使用格式:
cppmaker __filename__ __opinions__（为g++的选项，因为底层目前使用的是g++）
fcppmaker使用格式:
fcppmaker（编译文件，请保证文件makelists.ml存在且格式无误）
fcppmaker -m（同直接使用）
fcppmaker -e（编辑makelists.ml，默认使用vim）
makelists.ml为fcppmaker的配置文件，格式如下：
filename: __filename__
opinions: __opinions__
（注意冒号后的空格）
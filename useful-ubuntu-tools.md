无法在python上import ROOT  
install libroot-bindings-python-dev
删除ubutuntu后删除grub
You will be doing this from Windows 10. No bootable media required.

Where bootrec /fixmbr, bootsect /nt60 and the Ubuntu live with the boot-repair suggestions have failed, this has worked for me:

(This answer borrowed verbatim from here)

Run a cmd.exe process with administrator privileges
Run diskpart
Type: list disk then sel disk X where X is the drive your boot files reside on
Type list vol to see all partitions (volumes) on the disk (the EFI volume will be formatted in FAT, others will be NTFS)
Select the EFI volume by typing: sel vol Y where Y is the SYSTEM volume (this is almost always the EFI partition)
For convenience, assign a drive letter by typing: assign letter=Z: where Z is a free (unused) drive letter
Type exit to leave disk part
While still in the cmd prompt, type: Z: and hit enter, where Z was the drive letter you just created.
Type dir to list directories on this mounted EFI partition
If you are in the right place, you should see a directory called EFI
Type cd EFI and then dir to list the child directories inside EFI
Type rmdir /S ubuntu to delete the ubuntu boot directory
 
安装nvidia driver:
sudo ./NVIDIA-Linux-x86_64-410.57.run --no-x-check
generate new security key
disable secure boot
vphys@gl504gw:~$ nvidia-smi 
Thu May  2 13:07:58 2019       
+-----------------------------------------------------------------------------+
| NVIDIA-SMI 418.56       Driver Version: 418.56       CUDA Version: 10.1     |
|-------------------------------+----------------------+----------------------+
| GPU  Name        Persistence-M| Bus-Id        Disp.A | Volatile Uncorr. ECC |
| Fan  Temp  Perf  Pwr:Usage/Cap|         Memory-Usage | GPU-Util  Compute M. |
|===============================+======================+======================|
|   0  GeForce RTX 2070    Off  | 00000000:01:00.0 Off |                  N/A |
| N/A   56C    P8    11W /  N/A |    295MiB /  7952MiB |     13%      Default |
+-------------------------------+----------------------+----------------------+
                                                                               
+-----------------------------------------------------------------------------+
| Processes:                                                       GPU Memory |
|  GPU       PID   Type   Process name                             Usage      |
|=============================================================================|
|    0      1997      G   /usr/lib/xorg/Xorg                           116MiB |
|    0      2213      G   /usr/bin/gnome-shell                         102MiB |
|    0      2618      G   fcitx-qimpanel                                10MiB |
|    0      2775      G   ...quest-channel-token=2964120753433562152    65MiB |
+-----------------------------------------------------------------------------+
vphys@gl504gw:~$ nvidia-smi 
Thu May  2 13:07:58 2019       
+-----------------------------------------------------------------------------+
| NVIDIA-SMI 418.56       Driver Version: 418.56       CUDA Version: 10.1     |
|-------------------------------+----------------------+----------------------+
| GPU  Name        Persistence-M| Bus-Id        Disp.A | Volatile Uncorr. ECC |
| Fan  Temp  Perf  Pwr:Usage/Cap|         Memory-Usage | GPU-Util  Compute M. |
|===============================+======================+======================|
|   0  GeForce RTX 2070    Off  | 00000000:01:00.0 Off |                  N/A |
| N/A   56C    P8    11W /  N/A |    295MiB /  7952MiB |     13%      Default |
+-------------------------------+----------------------+----------------------+
                                                                               
+-----------------------------------------------------------------------------+
| Processes:                                                       GPU Memory |
|  GPU       PID   Type   Process name                             Usage      |
|=============================================================================|
|    0      1997      G   /usr/lib/xorg/Xorg                           116MiB |
|    0      2213      G   /usr/bin/gnome-shell                         102MiB |
|    0      2618      G   fcitx-qimpanel                                10MiB |
|    0      2775      G   ...quest-channel-token=2964120753433562152    65MiB |
+-----------------------------------------------------------------------------+


Downgrad Java

vphys@gl504gw:~$ update-java-alternatives --list
java-1.11.0-openjdk-amd64      1111       /usr/lib/jvm/java-1.11.0-openjdk-amd64
java-1.8.0-openjdk-amd64       1081       /usr/lib/jvm/java-1.8.0-openjdk-amd64
vphys@gl504gw:~$ sudo update-java-alternatives --set /usr/lib/jvm/java-1.8.0-openjdk-amd64
java -version
javac  -version

pdf90 input.pdf
pdf180 input.pdf
pdf270 input.pdf


CTRL + U - 剪切光标前的内容
CTRL + K - 剪切光标至行末的内容
CTRL + Y - 粘贴
CTRL + E - 移动光标到行末
CTRL + A - 移动光标到行首
ALT + F - 跳向下一个空格
ALT + B - 跳回上一个空格
ALT + Backspace - 删除前一个单词
CTRL + W - 剪切光标后一个单词
Shift + Insert - 向终端内粘贴文本
如果.bashrc 损坏，可以从 /etc/skel/.bashrc　复制一个default
有一系列文件名在fileList.dat中。按照这个名单压缩文件到new.tar
tar -cvzf new.tar -T fileList.dat
将大文件拆分
split -b 10M new.tar "new.tar.part"
用zip压缩file.dat上所列的文件。-＠为读取STDIN
zip zipname -@ < file.dat 

合并text 
cat mpwfile01.txt mpwfile02.txt mpwfile03.txt mpwfile04.txt > check.dat
拆分text
awk \"{outfile=sprintf(\"splittedfile%02d.txt\",NR/5000+1);print > outfile} filename 
按500行划分
split -l 500 all.dat task.dat

将损坏文件列单和完整文件列单比较，并打印相同行以及行号（完整文件里的行号）
 awk 'NR==FNR{aa[$0]++;next}($0 in aa){print FNR}' failfile.dat comparefile.dat>>linenumber.dat
比较两个文件，打印不相同行的内容
awk 'NR==FNR{Arr[$0]++;next}!($0 in Arr){print $0}' done.dat all.dat>>differ.dat 
打印不相同行的行数
awk 'NR==FNR{Arr[$0]++;next}!($0 in Arr){print FNR}' failfile.dat comparefile.dat>>linenumber.dat

比较文件，打印相同行
join file1.dat file2.dat 

scp多个文件
scp mekarski@cedar.computecanada.ca:/scratch/mekarski/Sept2017WaterData/FitCleanRoot/\{Analysis_r0000105199_s003_p000_clean.root,Analysis_r0000105199_s000_p000_clean.root,Analysis_r0000105199_s001_p000_clean.root,Analysis_r0000105199_s002_p000_clean.root\}

比较文件，标记相同和不同行数。如果file1中包含了file2, 打印file1中不含file2的行
comm -23 file1 file2
-1 不显示只在第1个文件里出现过的列。
-2 不显示只在第2个文件里出现过的列。
-3 不显示只在第1和第2个文件里出现过的列。

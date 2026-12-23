Đề bài:
```
I have built my own Git server with my own rules!

You can clone the challenge repo using the command below.

git clone ssh://git@xebec.cylabacademy.net:14112/git/challenge.git

Here's the password: 2c102d6a

Check the README to get your flag!
```

Sau khi clone xuống ta nhận được một file md có nội dung sau:
```
# MyGit

### If you want the flag, make sure to push the flag!

Only flag.txt pushed by ```root:root@academy``` will be updated with the flag.

GOOD LUCK!
```
=> Lúc bạn đẩy code lên server (git push), server biết tài khoản nào đang gửi. Nhưng nó không tự động ghi đè hay kiểm tra xem tên Author bên trong từng commit có khớp với tài khoản đó hay không. --local giới hạn cấu hình trong file repo hiện tại, tránh làm bản toàn bộ cấu hình trong máy.

```
┌──(kali㉿kali)-[~/Desktop]
└─$ git clone ssh://git@xebec.cylabacademy.net:14112/git/challenge.git
Cloning into 'challenge'...
The authenticity of host '[xebec.cylabacademy.net]:14112 ([77.113.98.131]:14112)' can't be established.
ED25519 key fingerprint is: SHA256:1odBG5QS6s8zkw/oWmi0D5GNF7TlseIjzjR/3WUihM4
This host key is known by the following other names/addresses:
    ~/.ssh/known_hosts:91: [hashed name]
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '[xebec.cylabacademy.net]:14112' (ED25519) to the list of known hosts.
git@xebec.cylabacademy.net's password: 
remote: Enumerating objects: 3, done.
remote: Counting objects: 100% (3/3), done.
remote: Compressing objects: 100% (2/2), done.
remote: Total 3 (delta 0), reused 0 (delta 0), pack-reused 0
Receiving objects: 100% (3/3), done.
                                                                                               
┌──(kali㉿kali)-[~/Desktop]
└─$ cd challenge    
                                                                                               
┌──(kali㉿kali)-[~/Desktop/challenge]
└─$ git config --local user.name "root"                               
                                                                                               
┌──(kali㉿kali)-[~/Desktop/challenge]
└─$ git config --local user.email "root@academy"
                                                                                               
┌──(kali㉿kali)-[~/Desktop/challenge]
└─$ echo "" > flag.txt                                                             
                                                                                               
┌──(kali㉿kali)-[~/Desktop/challenge]
└─$ git add flag.txt                            
                                                                                               
┌──(kali㉿kali)-[~/Desktop/challenge]
└─$ git commit -m "Add flag.txt"                
[master ef0fc98] Add flag.txt
 1 file changed, 1 insertion(+)
 create mode 100644 flag.txt
                                                                                               
┌──(kali㉿kali)-[~/Desktop/challenge]
└─$ git push -u origin HEAD     
git@xebec.cylabacademy.net's password: 
Enumerating objects: 4, done.
Counting objects: 100% (4/4), done.
Delta compression using up to 4 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 264 bytes | 264.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Author matched and flag.txt found in commit...
remote: Congratulations! You have successfully impersonated the root user
remote: Here's your flag: academy{1mp3rs0n4t4_g17_345y_**********}
To ssh://xebec.cylabacademy.net:14112/git/challenge.git
   3004e4e..ef0fc98  HEAD -> master
branch 'master' set up to track 'origin/master'.

```
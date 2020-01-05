githuba baglanırken her seferinde https sifresi girmekle ugrasmamak icin ssh key eklemek gerekiyor.
2 key olusuturuluyor private ve public , private olan bilgisayarımızda duruyor, public olan baglanmak istedigimiz makinaya(biz github a baglanmaya calısıyoruz) koyuyoruz 
ben su komutlarla yaptım: windows da command promptan  
--> C:\Users\youruser>ssh-keygen"
_`Generating public/private rsa key pair.`_
_`Enter file in which to save the key (C:\Users\erman/.ssh/id_rsa): mynicesshkey`_
_`Enter passphrase (empty for no passphrase):`_
_`Enter same passphrase again:`_
_`Your identification has been saved in mynicesshkey.`_
_`Your public key has been saved in mynicesshkey.pub.`_
_`The key fingerprint is:`_
_`SHA256:NxM+9WmNi1g0cUHE/9GydHINBFJlQmFPjbA2DpH41bc eren-sina@LAPTOP-PMEQAMFM`_
_`The key's randomart image is:`_
_`+---[RSA 2048]----+`_
_`|         .o+X@X+ |`_
_`|        . .+.O= o|`_
_`|         .o.B .++|`_
_`|         ..B ++E*|`_
_`|        S * o.=*+|`_
_`|         . * o...|`_
_`|          . . .  |`_
_`|                 |`_
_`|                 |`_
_`+----[SHA256]-----+`_
ben sifre girmedim, sadece key adini sordugu yerde "mynicesshkey" dedim  siz istediginiz ismi verebilirsiniz. 
sifre girerseniz her seferinde keyin sifresini sorar. bence sifre girmeyin bos gecin kolaylık olur.
işlem bitince WindowsKullaniciAdiniz/.ssh  kalsoru altında 2 key olusturucak
.pub ile biten dosyanın içerigini githubda ssh ley olarak eklemek gerekiyor.
su yazının sonunda githuba nasıl eklediginiz gostermiş:
https://mertcangokgoz.com/github-ssh-key-olusturma-islemi/
yazıyı linux icin yazmıs ben key olusturma bolumunu o yuzden kendi windows makinamda calıstırıp kodları yukarıda ayrıca yaptım
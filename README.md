# OverTheWire - walkthrough - bandit

*Just my way to do this*

## Level 1 

```shell
ls
cat readme
```

## Level 2

```shell
ls
cat ./-
```

## Level 3

```shell
ls
cat "spaces in this filename"
```

## Level 4

```shell
ls
cd inhere
ls -la
cat .hidden
```

## Level 5

```shell
file ./*
cat ./-file07
```

## Level 6

```shell
find . -type f -size 1033c -readable ! -executable
```

## Level 7

```shell
find / -user bandit7 -group bandit6 -size 33c 2>/dev/null
```

## Level 8

```shell
grep millionth data.txt
```

## Level 9

```shell
sort data.txt | uniq -u
```

## Level 10

```shell
strings data.txt | grep "="
```

## Level 11

```shell
cat data.txt
cat data.txt | base64 --decode
```

## Level 12

```shell
cat data.txt | tr '[a-z][A-Z]' '[n-za-m][N-ZA-M]'
```

## Level 12

```shell
cat data.txt
mkdir /tmp/miazga
cd /tmp/miazga
xxd -r ~/data.txt > datax2.txt
file datax2.txt
gunzip data2.txt
ls
gunzip datax2.txt
mv datax2.txt datax2.gz
gunzip datax2.gz
ls
file datax2
mv datax2 datax3.bz2
bzip2 -d datax3.bz2
ls
file datax3
mv datax3 datax4.gz
gunzip datax4.gz
ls
file datax4
mv datax4 datax5.tar
tar -xf datax5.tar
ls
file data5.bin
mv data5.bin datax6.tar
tar -xf datax6.tar
ls
file data6.bin
mv data6.bin datax7.bz2
bzip2 -d datax7.bz2
ls
file datax7
mv datax7 datax8.tar
tar -xf datax8.tar
ls
file data8.bin
mv data8.bin datax9.gz
gunzip datax9.gz
ls
file datax9
cat datax9
```

## Level 13

```shell
ls
ssh -i sshkey.private bandit14@bandit.labs.overthewire.org -p 2220
```

## Level 14

```shell
nc localhost 30000
```

## Level 15

```shell
openssl s_client localhost:30000
```


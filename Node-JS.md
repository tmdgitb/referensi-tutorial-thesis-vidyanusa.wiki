# Intro
Halaman ini berisi langkah-langkah pemasangan Node JS dengan lokal komputer. Langkah-langkah terurut dari atas ke bawah. **Node JS berperan sebagai backend yang digunakan untuk mengelola perintah ke Mongo DB dan fungsi backend lainnya**. 

## Install
Pilih sesuai OS yang digunakan dapat di unduh di [sini](https://nodejs.org/en/download/)

## Cek versi
Ketikan `node -v` di command prompt untuk cek versi yang terpasang.

## NPM install Apabila menggunakan proxy ITB
Memasang

`npm config set https-proxy http://userproxy:passproxy@cache.itb.ac.id:8080`

`npm config set proxy http://userproxy:passproxy@cache.itb.ac.id:8080`

Mereset

`npm config rm proxy`

`npm config rm https-proxy`

`unset HTTP_PROXY`

`unset HTTPS_PROXY`

`unset http_proxy`

`unset https_proxy`


## Bahan referensi belajar lainnya yang digunakan dalam Vidyanusa
[Tutorials Point](https://www.tutorialspoint.com/nodejs/nodejs_tutorial.pdf)
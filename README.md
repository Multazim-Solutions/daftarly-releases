# দফতারলি (Daftarly)

দফতারলি নিজের ও পরিবারের টাকার হিসাব রাখার অ্যাপ: আয়, খরচ, অ্যাকাউন্ট, বাজেট, সঞ্চয়, ঋণ ও বিনিয়োগ এক জায়গায়, বাংলা ও ইংরেজিতে। ইন্টারনেট না থাকলেও এন্ট্রি লেখা যায়, পরে নিজে থেকেই সার্ভারে চলে যায়।

এখানে শুধু Android অ্যাপের ফাইলগুলো আছে, অ্যাপের কোড নেই।

## ইনস্টল করা

Android ৭.০ বা এর পরের ফোন লাগবে।

1. [সর্বশেষ রিলিজ](https://github.com/Multazim-Solutions/daftarly-releases/releases/latest) পাতা থেকে `daftarly-` দিয়ে শুরু হওয়া `.apk` ফাইলটি ফোনে ডাউনলোড করুন।
1. ফাইলটি খুলুন। ফোন প্রথমবার অনুমতি চাইলে যে অ্যাপ দিয়ে ফাইলটি খুলেছেন (যেমন Chrome), তার জন্য "Allow from this source" চালু করুন।
1. ইনস্টল চাপুন, তারপর অ্যাপ খুলে সাইন ইন করুন।

## আপডেট করা

অ্যাপ দিনে একবার নিজেই দেখে নতুন ভার্সন এসেছে কি না, আর এলে হোমে জানায়। নিজে দেখতে চাইলে সেটিংস → অ্যাপ আপডেট → "আপডেট আছে কি না দেখুন" চাপুন। আপনি না বললে কিছুই ডাউনলোড বা ইনস্টল হয় না।

আপডেট শুধু অ্যাপের ভেতর থেকেই ইনস্টল হয়। আপডেটের জন্য দফতারলি কখনো অ্যাপ আনইনস্টল করতে বা অন্য কোথাও থেকে ডাউনলোড করতে বলে না। আনইনস্টল করলে যেসব এন্ট্রি এখনো সার্ভারে যায়নি সেগুলো মুছে যাবে, একই ফোনে অন্য অ্যাকাউন্টের এন্ট্রি থাকলে সেগুলোও।

## ফাইল যাচাই করা

ফাইল শুধু এই পাতা থেকেই নিন। ফাইলটি আসল কি না কম্পিউটারে মিলিয়ে দেখতে পারেন: নিচের কমান্ডে যে লেখা আসবে, তা রিলিজের পাতায় দেওয়া SHA-256-এর সঙ্গে হুবহু মিলতে হবে। না মিললে ইনস্টল করবেন না।

অ্যাপটি কোন সার্টিফিকেট দিয়ে সাইন করা, তার SHA-256 [দফতারলির ওয়েবসাইটে](https://daftarty.multazimsolutions.com/android-certificate.txt) দেওয়া আছে, এই পাতার বাইরে আলাদা জায়গায় মিলিয়ে দেখার জন্য। `apksigner verify --print-certs` কমান্ডে যে SHA-256 আসে, তা সেটির সঙ্গে মিলতে হবে।

```sh
shasum -a 256 daftarly-1.0.0.apk                    # macOS, Linux
certutil -hashfile daftarly-1.0.0.apk SHA256        # Windows
```

______________________________________________________________________

# Daftarly

Daftarly keeps your own and your family's money records: income, expenses, accounts, budgets, savings, loans and investments in one place, in Bengali and English. You can write entries without internet; they go to the server by themselves later.

This page holds only the Android app's files, not its code.

## Install

You need a phone with Android 7.0 or later.

1. From the [latest release](https://github.com/Multazim-Solutions/daftarly-releases/releases/latest), download the `.apk` file whose name starts with `daftarly-` to your phone.
1. Open the file. The first time, the phone may ask for permission: turn on "Allow from this source" for the app you opened the file with (Chrome, for example).
1. Press Install, then open the app and sign in.

## Update

Once a day the app looks for a new version by itself and tells you on Home when there is one. To look yourself, go to Settings → App updates → "Check for updates". Nothing is downloaded or installed until you say so.

Updates install only inside the app. Daftarly never asks you to remove the app, or to download it from somewhere else, to update. Removing it deletes the entries that have not reached the server yet, including those of any other account used on the same phone.

## Check a file

Take the file only from this page. To make sure it is the real one, compare it on a computer: what the command prints must match the SHA-256 on the release's page exactly. If it doesn't, don't install it.

The SHA-256 of the certificate the app is signed with is on [Daftarly's website](https://daftarty.multazimsolutions.com/android-certificate.txt), so that you can compare it somewhere other than this page. The SHA-256 that `apksigner verify --print-certs` prints must match it.

```sh
shasum -a 256 daftarly-1.0.0.apk                    # macOS, Linux
certutil -hashfile daftarly-1.0.0.apk SHA256        # Windows
```

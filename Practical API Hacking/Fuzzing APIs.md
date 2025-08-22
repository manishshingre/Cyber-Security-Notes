On machine Bookstore on tryhackme

- You will find API documentation. Choose anyone API and set it up on Burp
- You can see v2 present in the API. So many times the previous versions contain vernabilities so try hitting v1. we get 200 ok. the content length is also same means data is same.
- Now try fuzzing for any other field materialistic like books. in intruder add fuzzer and set payload to dirb>small.txt
- do the same for parameters as well
- we get v1 right and parameters as show right. Input in url.
- Now fuzz for parameters value. and use common.txt

### Using wfuzz
- ```
```
wfuzz -c -z file,/usr/share/wordlists/dirb/common.txt --sc 200 'urlshow=FUZZ'
```

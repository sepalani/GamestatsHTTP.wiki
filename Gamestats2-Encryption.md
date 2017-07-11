# DWCi_EncSessionEncrypt

```C++
struct data_info
{
  uint32_le pid;
  uint32_le data_size;
};
DWCi_EncSessionEncrypt(char* dest, struct data_info* info, uint32_t info_size, char* data, uint32_t data_size);
```

This function is used to encrypt Gamestats2 data payload.
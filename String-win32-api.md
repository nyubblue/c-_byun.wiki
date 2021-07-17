1. 👍  #include<tchar.h>
wstring str = L"xin chào";
LPCWSTR lp = wstr.c_str();
MessageBoxW(NULL, str.c_str(), L"cửa sổ", 0);
string str = "This is a string";
wstring wstr;
wstr.assign(str.begin(), str.end());

LPWSTR = &wstr[0];
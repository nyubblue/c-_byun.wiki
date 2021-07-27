🔢 In programming, ther are 2 types of char : char(1 bytes) and wchar(2 bytes)

🔢 ANSI Strings : 
- ASCII - used 7 bits for encoding
- ANSI - used 8 bits for encoding
- Each character uses 1 byte
- For encoding the characters, we are using UTF-8 encoding format
Note: microsoft windows use UTF-16 characters encoding

🔢 Windows data types:

*************************************************************
* STT      *      typedef        *        definition        *
*************************************************************
*  1       *       CHAR          *          char            *
*************************************************************
*  2       *    PSTR or LPSTR    *          char*           *
*************************************************************
*  3       *   PCSTR or LPCSTR   *          const char*     *
*************************************************************
*  4       *      WCHAR          *          wchar_t         *
*************************************************************
*  5       *   PWSTR or LPWSTR   *          wchar_t*        *
*************************************************************
*  6       *  PCWSTR or LPCWSTR  *         const wchar_t*   *
*************************************************************
*  7       *     TCHAR           *         WCHAR or char    *
*************************************************************
*  8       *     LPTSTR          *         TCHAR*           *
*************************************************************
*  9       *     LPCTSTR         *        const TCHAR*      *
*************************************************************

🔢 MSDN

************************************************************************
*       *              MACRO             *     Unicode   *    ANSI     *
************************************************************************
* STT   *  Data Types * TCHAR            *     wchar_t   *    char     *
************************************************************************
*   1   *  String     * TEXT("Hello")    *     L"Hello"  *    "Hello"  *
************************************************************************
*   2   *  String     * _T('W')          *     L'W'      *    'W'      *
************************************************************************

🔢 declare: include <tchar.h> for TCHAR Data types

🔢 Keywork: "working with Strings" 
SetWindowText function changes the text of the specified window's title bar (if it has one). If the specified window is a control, the text of the control is changed. However, SetWindowText cannot change the text of a control in another application.
 



     
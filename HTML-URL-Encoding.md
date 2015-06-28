[Home] (Home)

## URL Encoding
When text is sent over the Internet it needs to be encoded to ensure it is interpreted correctly. Characters like space, tab, comma or semi-colon could be interpreted as field separators whereas other characters like ampersands and slashes are special characters for protocols like HTTP.

To avoid confusion you need to encode characters that could be misinterpreted in a special format called URL encoding. This requires you to replace the character with a specific escape sequence. For example, **space** is replaced by the octal value of its ASCII encoding **%20**.

You can find a full list of character mappings [here] (http://www.w3schools.com/tags/ref_urlencode.asp)

Most Internet software, such as Web browsers, automatically apply URL Encoding to messages like POST bodies.

## References

http://www.w3schools.com/tags/ref_urlencode.asp

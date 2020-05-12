# Please follow these steps to install

(1) Download and install Node.js from [Node.js downloads](https://nodejs.org/en/download/). Please use the LTS release.

(2) Open a Terminal or cmd.exe on Windows, and type `node -v`. Ensure you see the something similar to the following, this ensures that Node.js is properly installed  
`v12.16.2`

(2) Clone this repository to a folder, say `[sockem]`

(3) Run using this command -> `node [sockem]\lib\socks5.js`

(4) You should see output similar to the following
```
[SOCKS5] Starting the SOCKS5 server...
[SOCKS5] Initializing the logs.
[SOCKS5] Server listening on :::1080
```

## Testing your installation

Run Google Chrome using this command, or similar for your OS, and you should see Richard Stallman's page show up instead 😉  
```
"c:\Program Files (x86)\Google\Chrome\Application\chrome.exe" --proxy-server="socks5://localhost:1080"  http://kakao/
```
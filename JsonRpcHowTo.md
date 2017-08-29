# HowTo: Using the JSON-RPC API
LuCI provides some of its libraries to external applications through a JSON-RPC API.
This Howto shows how to use it and provides information about available functions.


## Basics
To enable the API, install the following package and restart <code>uhttpd</code>:

```bash
opkg install luci-mod-rpc
/etc/init.d/uhttpd restart
```

LuCI comes with an efficient JSON De-/Encoder together with a JSON-RPC-Server which implements the **JSON-RPC 1.0** and 2.0 (partly) specifications. The LuCI JSON-RPC server offers several independent APIs. Therefore you have to use **different URLs for every exported library**.
Assuming your LuCI-Installation can be reached through `/cgi-bin/luci`, any exported library can be reached via `/cgi-bin/luci/rpc/LIBRARY`.

## Authentication
Most exported libraries will require a valid authentication to be called with. If you get an `HTTP 403 Forbidden` status code you are probably missing a valid authentication token.
To get such a token you have to call the `login` method of the RPC-Library `auth`. Following our example from above this login function would be provided at `/cgi-bin/luci/rpc/auth`. The function accepts 2 parameters: `username` and `password` (of a valid user account on the host system) and returns an authentication token.

Example:
```bash
curl http://<hostname>/cgi-bin/luci/rpc/auth --data '
{
  "id": 1,
  "method": "login",
  "params": {
    "username": "someuser",
    "password": "somesecret"
  }
}'
```

response:
```json
{"id":1,"result":"65e60c5a93b2f2c05e61681bf5e94b49","error":null}
```

If you want to call any exported library which requires an authentication token you have to '''append it as an URL parameter ''auth''''' to the RPC-Server URL. So instead of calling '''/cgi-bin/luci/rpc/''LIBRARY''''' you have to call '''/cgi-bin/luci/rpc/''LIBRARY''?auth=''TOKEN'''''.

If your JSON-RPC client is Cookie-aware (like most browsers are) you will receive the authentication token also with a session cookie and probably don't have to append it to the RPC-Server URL.


## Exported Libraries
### uci
The UCI-Library '''/rpc/uci''' offers functionality to interact with the Universal Configuration Interface.

'''Exported Functions:'''
* [https://htmlpreview.github.io/?https://raw.githubusercontent.com/openwrt/luci/master/documentation/api/modules/luci.model.uci.html#Cursor.add (string) add(config, type)]
* [https://htmlpreview.github.io/?https://raw.githubusercontent.com/openwrt/luci/master/documentation/api/modules/luci.model.uci.html#Cursor.apply (integer) apply(config)]
* [https://htmlpreview.github.io/?https://raw.githubusercontent.com/openwrt/luci/master/documentation/api/modules/luci.model.uci.html#Cursor.changes (object) changes([config])]
* [https://htmlpreview.github.io/?https://raw.githubusercontent.com/openwrt/luci/master/documentation/api/modules/luci.model.uci.html#Cursor.commit (boolean) commit(config)]
* [https://htmlpreview.github.io/?https://raw.githubusercontent.com/openwrt/luci/master/documentation/api/modules/luci.model.uci.html#Cursor.delete (boolean) delete(config, section[, option])]
* [https://htmlpreview.github.io/?https://raw.githubusercontent.com/openwrt/luci/master/documentation/api/modules/luci.model.uci.html#Cursor.delete_all (boolean) delete_all(config[, type])]
* [https://htmlpreview.github.io/?https://raw.githubusercontent.com/openwrt/luci/master/documentation/api/modules/luci.model.uci.html#Cursor.foreach (array) foreach(config[, type])]
* [https://htmlpreview.github.io/?https://raw.githubusercontent.com/openwrt/luci/master/documentation/api/modules/luci.model.uci.html#Cursor.get (mixed) get(config, section[, option])]
* [https://htmlpreview.github.io/?https://raw.githubusercontent.com/openwrt/luci/master/documentation/api/modules/luci.model.uci.html#Cursor.get_all (object) get_all(config[, section])]
* [https://htmlpreview.github.io/?https://raw.githubusercontent.com/openwrt/luci/master/documentation/api/modules/luci.model.uci.html#Cursor.get (mixed) get_state(config, section[, option])]
* [https://htmlpreview.github.io/?https://raw.githubusercontent.com/openwrt/luci/master/documentation/api/modules/luci.model.uci.html#Cursor.revert (boolean) revert(config)]
* [https://htmlpreview.github.io/?https://raw.githubusercontent.com/openwrt/luci/master/documentation/api/modules/luci.model.uci.html#Cursor.section (name) section(config, type, name, values)]
* [https://htmlpreview.github.io/?https://raw.githubusercontent.com/openwrt/luci/master/documentation/api/modules/luci.model.uci.html#Cursor.set (boolean) set(config, section, option, value)]
* [https://htmlpreview.github.io/?https://raw.githubusercontent.com/openwrt/luci/master/documentation/api/modules/luci.model.uci.html#Cursor.tset (boolean) tset(config, section, values)]

### fs
The Filesystem library '''/rpc/fs''' offers functionality to interact with the filesystem on the host machine.

'''Exported Functions:'''

* [https://htmlpreview.github.io/?https://raw.githubusercontent.com/openwrt/luci/master/documentation/api/modules/luci.fs.html Complete luci.fs library]

'''Note:''' All functions are exported as they are except for ''readfile'' which encodes its return value in base64 and ''writefile'' which only accepts base64 encoded data as second argument. Note that both functions will only be available when the ''luasocket'' packet is installed on the hostsystem.

### sys
The System library '''/rpc/sys''' offers functionality to interact with the operating system on the host machine.

'''Exported Functions:'''
* [https://htmlpreview.github.io/?https://raw.githubusercontent.com/openwrt/luci/master/documentation/api/modules/luci.sys.html Complete luci.sys library]
* [https://htmlpreview.github.io/?https://raw.githubusercontent.com/openwrt/luci/master/documentation/api/modules/luci.sys.group.html Complete luci.sys.group library] with prefix '''group.'''
* [https://htmlpreview.github.io/?https://raw.githubusercontent.com/openwrt/luci/master/documentation/api/modules/luci.sys.net.html Complete luci.sys.net library] with prefix '''net.'''
* [https://htmlpreview.github.io/?https://raw.githubusercontent.com/openwrt/luci/master/documentation/api/modules/luci.sys.process.html Complete luci.sys.process library] with prefix '''process.'''
* [https://htmlpreview.github.io/?https://raw.githubusercontent.com/openwrt/luci/master/documentation/api/modules/luci.sys.user.html Complete luci.sys.user library] with prefix '''user.'''
* [https://htmlpreview.github.io/?https://raw.githubusercontent.com/openwrt/luci/master/documentation/api/modules/luci.sys.wifi.html Complete luci.sys.wifi library] with prefix '''wifi.'''

### ipkg
The IPKG library '''/rpc/ipkg''' offers functionality to interact with the package manager (IPKG or OPKG) on the host machine.

'''Exported Functions:'''
* [https://htmlpreview.github.io/?https://raw.githubusercontent.com/openwrt/luci/master/documentation/api/modules/luci.model.ipkg.html Complete luci.model.ipkg library]

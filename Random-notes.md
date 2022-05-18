## Playing with WebSocket API

### Setting up
Assume we have two Hydra Nodes listening on `127.0.0.1:4001` and `127.0.0.1:4002`.

Navigate a web browser (tested in Google Chrome) to <a href="about:blank" target="_blank">the blank page</a>, open "Console" tab in the Developer Tools, and type the following code:
```javascript
function wsApiConnection(name, uri) {
    const ws = new WebSocket(uri);
    const log = (tag, msg) => {
        const ts = Date.now();
        console.log(`${name} ${ts} ${new Date(ts).toISOString()} ${tag}: ${msg}`)
    };
    ws.open = e => log("open", e);
    ws.onmessage = e => log("message", e.data);
    ws.onerror = e => log("error", e);
    ws.onclose = e => log("close", `${e.code} ${e.reason}` + (e.wasClean ? "" : " unclean"));
    ws.sendJson = msg => ws.send(JSON.stringify(msg));
    return ws;
}

const ws1 = wsApiConnection("node 1", "ws://127.0.0.1:4001/");
const ws2 = wsApiConnection("node 2", "ws://127.0.0.1:4002/");
```

### Querying the UTxO set
```
> ws2.sendJson({tag: "GetUTxO"})
node 2 1652860328193 2022-05-18T07:52:08.193Z message: {"tag":"GetUTxOResponse","utxo":{"a3133b923318625a51d2f0f39efaa0ba26a94ba3820b6fd0a7c4dd40e4f1e902#0":{"address":"addr_test1vqg9ywrpx6e50uam03nlu0ewunh3yrscxmjayurmkp52lfskgkq5k","value":{"lovelace":10000000}},"8a1a513d971b48ae911a8267cedbb68355b036ff64ab76f10668ee3452f2839a#1":{"address":"addr_test1vru2drx33ev6dt8gfq245r5k0tmy7ngqe79va69de9dxkrg09c7d3","value":{"lovelace":990000000}},"bd279aad1fa00d7f5cd00b33ad0ae20ac493f29558809a110761b4d3136324a3#1":{"address":"addr_test1vqg9ywrpx6e50uam03nlu0ewunh3yrscxmjayurmkp52lfskgkq5k","value":{"lovelace":1000000000}}}}
```
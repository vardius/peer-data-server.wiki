Example usage:

```javascript
const express = require("express");
const path = require("path");
const http = require("http");
const PeerDataServer = require("peer-data-server");

const PORT = process.env.PORT || 3000;

const app = express();

if (process.env.NODE_ENV === "production") {
  app.use(express.static(path.join(__dirname, "build")));
  app.get("*", (req, res) =>
    res.sendFile(path.join(__dirname, "build", "index.html"))
  );
}

const appendPeerDataServer = PeerDataServer.default || PeerDataServer;
const server = http.createServer(app);

appendPeerDataServer(server);

server.listen(PORT, () => console.log(`Server started at port ${PORT}`));
```
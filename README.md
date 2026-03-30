const express = require("express");
const http = require("http");
const cors = require("cors");
const { Server } = require("socket.io");

const app = express();
app.use(cors());
app.use(express.json());

const server = http.createServer(app);

const io = new Server(server, {
  cors: {
    origin: "*",
  },
});

// Dummy DB
let users = [
  { _id: "1", email: "test1@gmail.com", isPro: false, banned: false },
  { _id: "2", email: "test2@gmail.com", isPro: true, banned: false },
];

let onlineUsers = [];

// APIs
app.get("/admin-stats", (req, res) => {
  res.json({
    users: users.length,
    revenue: 12000,
    activeSubs: users.filter(u => u.isPro).length,
    queries: 500,
  });
});

app.get("/users", (req, res) => {
  res.json(users);
});

app.post("/ban-user/:id", (req, res) => {
  users = users.map(u =>
    u._id === req.params.id ? { ...u, banned: true } : u
  );
  res.json({ success: true });
});

app.delete("/delete-user/:id", (req, res) => {
  users = users.filter(u => u._id !== req.params.id);
  res.json({ success: true });
});

// Socket
io.on("connection", (socket) => {
  console.log("User connected");

  socket.on("userOnline", (user) => {
    const data = {
      ...user,
      socketId: socket.id,
      city: "India",
      country: "IN",
    };

    onlineUsers.push(data);
    io.emit("liveUsers", onlineUsers);
  });

  socket.on("disconnect", () => {
    onlineUsers = onlineUsers.filter(u => u.socketId !== socket.id);
    io.emit("liveUsers", onlineUsers);
  });
});

// IMPORTANT for Render
const PORT = process.env.PORT || 5000;

server.listen(PORT, () => {
  console.log("Server running on port " + PORT);
});

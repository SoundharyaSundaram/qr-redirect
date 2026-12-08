const express = require("express");
const fs = require("fs");
const app = express();
app.use(express.json());

const FILE = "./destination.json";
const PASSWORD = process.env.ADMIN_PASSWORD;

let destination = "https://maps.app.goo.gl/6kUMsqWnRVm7heKG8";
try {
  destination = JSON.parse(fs.readFileSync(FILE, "utf8")).destination;
} catch {}

app.get("/go", (req, res) => {
  res.redirect(302, destination);
});

app.post("/update", (req, res) => {
  const { url, password } = req.body;
  if (!PASSWORD || password !== PASSWORD) return res.status(401).send("Unauthorized");
  if (!url || !url.startsWith("https://")) return res.status(400).send("Invalid URL");

  destination = url;
  fs.writeFileSync(FILE, JSON.stringify({ destination }));
  res.send("Destination updated!");
});

app.listen(process.env.PORT || 3000);

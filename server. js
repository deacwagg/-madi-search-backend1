
const express = require("express");
const cors = require("cors");

const app = express();

app.use(cors({
  origin: [
    "https://deacwagg.github.io"
  ]
}));

app.get("/search", async (req, res) => {
  try {
    const query = String(req.query.q || "").trim();

    if (!query || query.length > 200) {
      return res.status(400).json({
        error: "Invalid search query"
      });
    }

    const response = await fetch(
      "https://api.search.brave.com/res/v1/web/search?q=" +
      encodeURIComponent(query),
      {
        headers: {
          "Accept": "application/json",
          "X-Subscription-Token": process.env.BRAVE_API_KEY
        }
      }
    );

    if (!response.ok) {
      return res.status(502).json({
        error: "Brave search failed"
      });
    }

    const data = await response.json();

    res.json({
      results: (data.web?.results || []).slice(0, 10).map(item => ({
        title: item.title,
        url: item.url,
        description: item.description
      }))
    });

  } catch (error) {
    res.status(500).json({
      error: "Search service unavailable"
    });
  }
});

app.listen(process.env.PORT || 3000);

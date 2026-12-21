## Ahmad Karnib

Engineering student at the American University of Beirut, focused on AI and software engineering.

### Projects

**[Mise](https://github.com/Ahmad860187/FYP---AI-Restaurant-Management-System)** (final year project)
Restaurant system for small restaurants in Lebanon: POS, QR-table ordering, live kitchen display, recipe costing. I built the owner assistant, which answers questions in English, Arabic and Arabizi. The model only chooses a query and phrases the reply; every figure is filled in by the server. On a 60-question test set in English, Arabic and Arabizi, it picked the right query for all 42 answerable questions (40 before I added one retry) and turned down all 18 trick or out-of-scope ones.
FastAPI, PostgreSQL, React, TypeScript, Claude API

**[TechScout](https://github.com/Ahmad860187/TechScout)** (course project)
Chat assistant that finds the lowest listed price for an exact device across Lebanese shops. A model searches and reads shop pages; code verifies every price, stock and condition claim against a page read in the same turn. I built the Scout engine (agent loop, tools, verifier, shop reader) and the conversation layer. Evaluated with blind grading on sealed requests.
Python, FastAPI, OpenRouter, tool calling

**[Paper to Playground](https://github.com/Ahmad860187/paper-to-playground)** (hackathon)
Agent that turns a research paper and a short learning brief into an offline interactive page. The generated code is executed in V8 against tests taken from the brief, and repairs are kept only if they reduce the error score.
Python, LLM agents, V8

**[Crop type classification](https://github.com/Ahmad860187/CROP-KINDS-IMAGE-DETECTION-BASED-ON-SATELLITE-IMAGES)** (satellite imagery)
Classifies the crop in each field from a season of Sentinel-2 images (Sen4AgriNet, Catalonia 2020). Each parcel's band and NDVI time series is summarized into 21 features for a Random Forest over 18 crop classes.
Python, scikit-learn, pandas, netCDF4

**[PharmFind](https://github.com/Ahmad860187/PharmFind-App)**
Pharmacy ordering app for patients, pharmacists and drivers. I wrote the original Express backend and the PostgreSQL data layer.
React, TypeScript, Express, PostgreSQL

**[Clean Break MCP server](https://github.com/Ahmad860187/clean-break-mcp-server)**
MCP server with quote, booking and planning tools for a small moving company, and a terminal agent that uses them. The tools are covered by pytest.
FastMCP, OpenAI Agents SDK, Gemini

### Tools I use most

Python, TypeScript, FastAPI, React, PostgreSQL, Docker, GitHub Actions, pytest, Playwright, the OpenAI and Anthropic APIs

### Contact

[LinkedIn](https://www.linkedin.com/in/ahmad-karnib-6aa026282/) · [karnib.ahmad@gmail.com](mailto:karnib.ahmad@gmail.com)

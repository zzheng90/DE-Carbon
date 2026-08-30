**DE-Carbon maps the materials and element types in a Revit model to Environmental Product Declarations (EPD) in the German ÖKOBAUDAT database and reports embodied carbon (GWP, kg CO₂ eq) for every item.**

One-time setup


Install DE-Carbon from the Autodesk App Store and start Revit 2027.

Open any project and go to the DE-Carbon ribbon tab → LCA panel → Run.

On the first run a config file opens (%APPDATA%\DE-Carbon\config.json). Enter your own LLM API key — any OpenAI-compatible or Anthropic-compatible endpoint works (OpenAI, Anthropic, Azure OpenAI, a Qwen/DeepSeek endpoint, OpenRouter, a local server, …). Set provider, apiKey, and optionally model. Save the file.

Each analysis



Open the model you want to assess (a single file or a federated set — DE-Carbon reads the host document).

Click Run. DE-Carbon inventories every material (with its modelled volume) and every element type in use (with instance count and its materials), then matches each one to a real EPD in the German ÖKOBAUDAT database and reads its Global Warming Potential.

When it finishes, a results table appears: source object, matched EPD product, GWP per reference unit, GWP per BIM unit, item GWP total, the conversion basis, a confidence score, and a link to each dataset.

Review the rows — especially any marked estimated: or with a low confidence score — and click Export CSV to take the data into Excel, a carbon dashboard, or a report.

DE-Carbon is read-only; it never changes your model, adds parameters, or writes to the file.



Where it fits in your workflow



Early / concept design — order-of-magnitude embodied carbon from a massing or draft model in minutes; compare structural or envelope options.

Design development — turn the current model into a first bill of embodied carbon by material and by element type; find the few items driving most of the impact.

Green-building documentation — input data for DGNB / QNG / GEG / LEED embodied-carbon credits and for LCA tools, with a traceable link back to each ÖKOBAUDAT dataset.

Coordination — run it on a federated model for the combined inventory across architecture, structure and MEP.

It complements, and does not replace, a full LCA study: use it to steer design decisions quickly and to prepare the data a detailed assessment then refines.


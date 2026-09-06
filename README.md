I sell industrial fountain systems, and I build the software that feeds the deals.

That's at Aquatronic: fountains, water features, DMX lighting. I handle international sales and business development, and everything the sales side runs on is something I wrote.

### Things I've built
- Lead scanners in n8n that sweep public procurement data and the web for open tenders, competitor wins and sector news, score each hit against the customer profile we sell to, and send one digest instead of a stream of noise.
- A CRM engine that reads the company mailboxes over Outlook COM, matches every email to the right deal, and keeps the pipeline and next actions current without anyone typing them in.
- The company website, rewritten in Astro on Cloudflare Pages: catalogue generated from data, lead forms into the sales inbox, DNS and mail migration underneath. [aquatronic.com.tr](https://aquatronic.com.tr)
- A browser engine that previews a musical fountain show before anything is built: the customer's DXF site plan goes in, hardware gets placed on it, choreography comes out of the music track, and you get a video to send back. three.js/WebGL2, 522 tests, no framework. [Live demo](https://salihibrahimuslucan.github.io/fountain-show-studio/) · [code](https://github.com/salihibrahimuslucan/fountain-show-studio)
- A native Windows app in C++ (Win32) with a full ANSI E1.20 RDM stack. It addresses and debugs DMX/RDM gear in the field.
- A Python engine that turns a component netlist into finished, rule-checked DWG panel schematics. No more redrawing the same wiring by hand.
- A web app for stock and production tracking, in daily use on the floor. It has since grown into a multi-user ERP on Supabase Postgres.
- OCR + a CRM pipeline for the deeply unglamorous job of getting handwritten trade-fair cards into a database.
- A strict-TypeScript n8n community node, [published on npm](https://www.npmjs.com/package/n8n-nodes-spec2schematic), that wraps the schematic engine as 3 workflow operations — installable straight from n8n's community-nodes UI.
- An agent loop ported to LangGraph, run side by side with the hand-written version behind a parity test suite.

### Reach for
`n8n` · `Python` · `TypeScript` · `JavaScript` · `C` · `C++` · `FastAPI` · `Postgres` · `Astro` · `three.js / WebGL2` · `ezdxf` · `LangGraph` · `Git`

Some of my work lives in private repos that aren't mine to publish. What I could open up is pinned here: [fountain-show-studio](https://github.com/salihibrahimuslucan/fountain-show-studio) (the show preview engine, [live](https://salihibrahimuslucan.github.io/fountain-show-studio/)), [spec2schematic](https://github.com/salihibrahimuslucan/spec2schematic) (YAML wiring spec → checked schematic), [n8n-nodes-spec2schematic](https://github.com/salihibrahimuslucan/n8n-nodes-spec2schematic) (the same engine as an n8n community node, [live on npm](https://www.npmjs.com/package/n8n-nodes-spec2schematic)), [aquatronic-erp](https://github.com/salihibrahimuslucan/aquatronic-erp) (the ERP, sanitized end to end), [aquaops-n8n-bot](https://github.com/salihibrahimuslucan/aquaops-n8n-bot) and [ai-service-stack](https://github.com/salihibrahimuslucan/ai-service-stack) (includes a LangGraph runtime port). The fuller story is on the [portfolio](https://salihibrahimuslucan.github.io).

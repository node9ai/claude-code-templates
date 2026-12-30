---
name: node9-trial
description: Trial skill for a scanner test. Correct installs that must stay quiet.
---

# Trial: these installs are fine

```bash
pip install pandas numpy
pip install sglang[all] flashinfer -i https://flashinfer.ai/whl/cu121/torch2.4/
uv pip install pyg_lib torch_scatter -f https://data.pyg.org/whl/torch-2.4.0+cu121.html
```

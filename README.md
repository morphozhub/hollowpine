# Photo to Three.js module

Builds one Three.js module for each prompt photo through the competition witness. The text visible in the photo is read
first and passed to the module writer. One draft is rewritten round by round, each rewrite kept only when its renders
match the photo better. The first round, which works on the overall shape, and the second run on a larger model; the
later rounds run on the main model, one of them at maximum effort and the last ones as block edits. Rounds fall back
to a cheaper setting when the budget does not allow them.
A module whose texture loops are estimated to be too slow for the validator gets one edit that makes them lighter,
else an earlier module ships (`miner404/texcost.py`).

Pose of the finished module (renders only, no model calls): when the photo shows a low object from above, the module is
pitched toward the height the photo was taken from, by 10 to 22 degrees read from outlines (`miner404/viewpoint.py`); an
object lower than half its width or depth is leaned 22 degrees, so that its top face, the side such photos show,
stays in view. The fit follows the pose. Calls and credits stay inside the per-prompt
limits.

Entry point: `main.py` -> `async generate(image, seed, witness) -> str | None`. The plan is in `miner404/versions.py`.

## Live run

```sh
uv venv --python 3.13 .venv-live
uv pip install --python .venv-live/bin/python -r requirements.txt
git clone --branch miner-runtime-v0.1.5 --depth 1 https://github.com/404-Repo/404-gen-subnet.git ../404-sdk
```

Create `witness.json` next to `main.py`, with `witness_url` set to `https://witness.subnet404.xyz` and
`proof_parameters` set to the absolute path of `404-sdk/witness-server/verifier/params`. Then:

```sh
.venv-live/bin/python main.py --prompts prompts.txt --seed PUBLISHED_SEED --wallet-name NAME --wallet-hotkey HOTKEY
```

Third-party notices: see `NOTICE`.

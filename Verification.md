# Verification Suite

```bash
python tests/smoke_clean.py
python tests/test_gpu_gmres.py
python tests/test_gpu_post.py
python tests/test_milestone2.py
python tests/e2e_suite/run_e2e.py --hygiene-only --output-dir .work/e2e_suite/hygiene_check
```

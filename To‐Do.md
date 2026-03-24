* Detect categories using AI/ML on the domain-name itself, on the fly.
  * Train on base-lists used from UT1 for example, or on loading them in sdproxy.
  * Check [golearn](github.com/sjwhitworth/golearn).
  * Use a reputable [ONNX source](https://github.com/onnx/models), pretrained sets. Which one?
    * Train our self (python / scikit-learn) on several well-known/reputable list sources and make it available in ONNX format?
    * Use [fasttext](github.com/pgavlin/text/fasttext) model for determination and probability of categories?
  * Use [bloom-filters](github.com/bits-and-blooms/bloom/v3)?

* `list_url/list_urls` accept (local) files and not only URLs.
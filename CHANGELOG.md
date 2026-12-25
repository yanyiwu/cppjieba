# CHANGELOG

## Unreleased

+ deps: remove the limonp submodule dependency
+ fix: keep runs of ASCII letters and digits whole when cutting without HMM (`Cut(..., false)`, `CutForSearch(..., false)`), matching Python jieba's `cut(HMM=False)`
+ fix: end the HMM run at runes that are not Han characters, such as full-width punctuation, matching Python jieba; `（小明）` is now cut as `（/小明/）` instead of `（/小/明/）`

## v5.6.7

+ docs: document dictionary file formats
+ test: add `了解` segmentation regression coverage
+ test: replace copyrighted benchmark test data with synthetic text

## v5.6.6

+ fix: add `习总书记` to the main dictionary for the reported `和习` segmentation case
+ chore: remove stray `韩玉鉴赏` entry from the default user dictionary

## v5.6.5

+ deps: upgrade limonp to v1.0.2

Older release history is preserved in git tags.

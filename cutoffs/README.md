# Past cut-offs

One file per exam: `cutoffs/<exam-id>.json`. Official sources only: a year is shown in the app only when `official` is true and `sourceUrl` opens the exam body's own page or PDF.

```json
{
  "schema": 1,
  "exam": "<exam-id>",
  "kind": "qualifying",
  "title": "<what this line is for>",
  "unit": "<NTA percentile | marks | score | rank>",
  "outOf": null,
  "note": "<one sentence: what this number is not>",
  "series": [
    {
      "label": "General",
      "years": [
        {
          "year": 0,
          "value": null,
          "sourceUrl": "",
          "sourceName": "",
          "official": false,
          "checkedOn": "",
          "comparable": true
        }
      ]
    }
  ]
}
```

- `kind`: `qualifying` (one official line), `examples` (college-wise, labelled examples) or `none`.
- `value` is text as published. `null` means not out yet.
- `comparable` is false for a year whose pattern or total marks changed.
- `official` is true only when the figure was read on the exam body's own page. A figure with `official: false` came from a news portal and is not shown by the app until it is checked.

## Colorado Cougar Roadkill Data

### Before
[OrigColoradoCougarEncounters.xlsx](https://github.com/amckennafoster/flattenedfauna/files/3145068/OrigColoradoCougarEncounters.xlsx)

## After


## Florida Black Bear Roadkill Data

### Before 
[Black_Bear_Roadkill.xlsx](https://github.com/amckennafoster/flattenedfauna/files/3145025/Black_Bear_Roadkill.xlsx)

### After 
[Black_Bear_RoadkillByDecDate.xlsx](https://github.com/amckennafoster/flattenedfauna/files/3145021/Black_Bear_RoadkillByDecDate.xlsx)

Documentation (JSON)
```[
  {
    "op": "core/text-transform",
    "description": "Text transform on cells in column Column3 1 1 using expression value.toString()",
    "engineConfig": {
      "facets": [],
      "mode": "row-based"
    },
    "columnName": "Column3 1 1",
    "expression": "value.toString()",
    "onError": "keep-original",
    "repeat": false,
    "repeatCount": 10
  },
  {
    "op": "core/text-transform",
    "description": "Text transform on cells in column Column3 1 2 using expression value.toString()",
    "engineConfig": {
      "facets": [],
      "mode": "row-based"
    },
    "columnName": "Column3 1 2",
    "expression": "value.toString()",
    "onError": "keep-original",
    "repeat": false,
    "repeatCount": 10
  },
  {
    "op": "core/text-transform",
    "description": "Text transform on cells in column Column3 1 3 using expression value.toString()",
    "engineConfig": {
      "facets": [],
      "mode": "row-based"
    },
    "columnName": "Column3 1 3",
    "expression": "value.toString()",
    "onError": "keep-original",
    "repeat": false,
    "repeatCount": 10
  },
  {
    "op": "core/text-transform",
    "description": "Text transform on cells in column Column3 1 1 using expression grel:value + cells[\"Column3 1 2\"].value + cells[\"Column3 1 3\"].value",
    "engineConfig": {
      "facets": [],
      "mode": "row-based"
    },
    "columnName": "Column3 1 1",
    "expression": "grel:value + cells[\"Column3 1 2\"].value + cells[\"Column3 1 3\"].value",
    "onError": "keep-original",
    "repeat": false,
    "repeatCount": 10
  },
  {
    "op": "core/column-removal",
    "description": "Remove column Column3 1 2",
    "columnName": "Column3 1 2"
  },
  {
    "op": "core/column-removal",
    "description": "Remove column Column3 1 3",
    "columnName": "Column3 1 3"
  },
  {
    "op": "core/text-transform",
    "description": "Text transform on cells in column Column3 1 1 using expression value.toDate()",
    "engineConfig": {
      "facets": [],
      "mode": "row-based"
    },
    "columnName": "Column3 1 1",
    "expression": "value.toDate()",
    "onError": "keep-original",
    "repeat": false,
    "repeatCount": 10
  },
  {
    "op": "core/row-reorder",
    "description": "Reorder rows",
    "mode": "row-based",
    "sorting": {
      "criteria": [
        {
          "errorPosition": 1,
          "valueType": "date",
          "column": "Column3 1 1",
          "blankPosition": 2,
          "reverse": true
        }
      ]
    }
  }
]
```
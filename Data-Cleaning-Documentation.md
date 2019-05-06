### Cleaning Procedure?  This is from the R3 project.  I bolded things I think should change.

All tabular datasets will be subject to cleaning prior to being made available through the repository
Cleaning will include, as appropriate to each dataset:
        Removal of special characters
        Removal of blank rows and columns
        Standardization of case across column names and values
        Splitting of multi-value columns
        Standardization of recurring values within columns through faceting, clustering, and merging, including standardization of missing values as ~whitespace~ **"Null"**
        Removal of commas and other punctuation marks or symbols (i.e. "%", "$") from numeric values
        Trimming of whitespaces from text values
    When necessary, tabular data extracted from non-tabular datasets or spreadsheet files containing extensive formatting will be subject to additional cleaning in order to ensure appropriate conversion, including, as needed:
        Transformation of subdividing/subheader rows to column values to ensure clarity and machine-readability
        Removal of footnotes and other explanatory text
    Formatting of certain value types will be standardized across all repository datasets:
        Dates
            Dates will be consolidated into a single column, with values taking the format **YYYY-MMM-DD** (omitting the month and/or day elements when unavailable)
        Addresses
            Address components will be standardized into separate values across the following columns:
                Street Address
                City
                State
                Zip Code
        Geospatial Coordinates
            Geospatial coordinates will be standardized for display as both:
                ~Tuples ("(Latitude, Longitude)") in a "Location" column~ **(This is a waste of storage space)**
                Individual coordinates in separate "Latitude" and "Longitude" columns
    Specific cleaning procedures applied to each dataset will be documented
        R3 will maintain files reflecting the detailed cleaning history of each published dataset, which will be made available upon request
        Dataset version metadata will include a summary of data cleaning
    Standardized cleaning templates and scripts will be developed for repeated application to serially-produced, uniformly-formatted datasets relevant to the repository, such as annual or quarterly reports





## Cincinnati 311 Calls

### Before

### After

### Documentation


## Colorado Cougar Roadkill Data

### Before
[OrigColoradoCougarEncounters.xlsx](https://github.com/amckennafoster/flattenedfauna/files/3145068/OrigColoradoCougarEncounters.xlsx)

### After
[ColoradoCougarRoadkill.xlsx](https://github.com/amckennafoster/flattenedfauna/files/3145073/ColoradoCougarRoadkill.xlsx)

### Documentation (JSON)
```[
  {
    "op": "core/fill-down",
    "description": "Fill down cells in column Sex",
    "engineConfig": {
      "facets": [],
      "mode": "record-based"
    },
    "columnName": "Sex"
  },
  {
    "op": "core/fill-down",
    "description": "Fill down cells in column Cougar ID",
    "engineConfig": {
      "facets": [],
      "mode": "record-based"
    },
    "columnName": "Cougar ID"
  },
  {
    "op": "core/text-transform",
    "description": "Text transform on cells in column Age using expression value.toNumber()",
    "engineConfig": {
      "facets": [],
      "mode": "record-based"
    },
    "columnName": "Age",
    "expression": "value.toNumber()",
    "onError": "keep-original",
    "repeat": false,
    "repeatCount": 10
  },
  {
    "op": "core/row-star",
    "description": "Star rows",
    "engineConfig": {
      "facets": [
        {
          "type": "list",
          "name": "Status",
          "expression": "value",
          "columnName": "Status",
          "invert": false,
          "selection": [
            {
              "v": {
                "v": "Unknown",
                "l": "Unknown"
              }
            },
            {
              "v": {
                "v": "Unknwon",
                "l": "Unknwon"
              }
            },
            {
              "v": {
                "v": "Uncollared",
                "l": "Uncollared"
              }
            },
            {
              "v": {
                "v": "Alive",
                "l": "Alive"
              }
            }
          ],
          "selectNumber": false,
          "selectDateTime": false,
          "selectBoolean": false,
          "omitBlank": false,
          "selectBlank": true,
          "omitError": false,
          "selectError": false
        }
      ],
      "mode": "record-based"
    },
    "starred": true
  },
  {
    "op": "core/row-removal",
    "description": "Remove rows",
    "engineConfig": {
      "facets": [
        {
          "type": "list",
          "name": "Status",
          "expression": "value",
          "columnName": "Status",
          "invert": false,
          "selection": [
            {
              "v": {
                "v": "Unknown",
                "l": "Unknown"
              }
            },
            {
              "v": {
                "v": "Unknwon",
                "l": "Unknwon"
              }
            },
            {
              "v": {
                "v": "Uncollared",
                "l": "Uncollared"
              }
            },
            {
              "v": {
                "v": "Alive",
                "l": "Alive"
              }
            }
          ],
          "selectNumber": false,
          "selectDateTime": false,
          "selectBoolean": false,
          "omitBlank": false,
          "selectBlank": true,
          "omitError": false,
          "selectError": false
        }
      ],
      "mode": "record-based"
    }
  },
  {
    "op": "core/row-star",
    "description": "Star rows",
    "engineConfig": {
      "facets": [
        {
          "type": "list",
          "name": "Status",
          "expression": "value",
          "columnName": "Status",
          "invert": false,
          "selection": [
            {
              "v": {
                "v": "Dead",
                "l": "Dead"
              }
            },
            {
              "v": {
                "v": "Unknown",
                "l": "Unknown"
              }
            },
            {
              "v": {
                "v": "Unknwon",
                "l": "Unknwon"
              }
            },
            {
              "v": {
                "v": "Uncollared",
                "l": "Uncollared"
              }
            },
            {
              "v": {
                "v": "Alive",
                "l": "Alive"
              }
            }
          ],
          "selectNumber": false,
          "selectDateTime": false,
          "selectBoolean": false,
          "omitBlank": false,
          "selectBlank": true,
          "omitError": false,
          "selectError": false
        },
        {
          "type": "list",
          "name": "Occurrence",
          "expression": "value",
          "columnName": "Occurrence",
          "invert": false,
          "selection": [
            {
              "v": {
                "v": "Livestock Depredation",
                "l": "Livestock Depredation"
              }
            },
            {
              "v": {
                "v": "Shot killing goat",
                "l": "Shot killing goat"
              }
            },
            {
              "v": {
                "v": "Shot/Hunter",
                "l": "Shot/Hunter"
              }
            },
            {
              "v": {
                "v": "Shot/hunter",
                "l": "Shot/hunter"
              }
            },
            {
              "v": {
                "v": "Intraspecific Mort",
                "l": "Intraspecific Mort"
              }
            },
            {
              "v": {
                "v": "Livestock depredation",
                "l": "Livestock depredation"
              }
            },
            {
              "v": {
                "v": "Found dead",
                "l": "Found dead"
              }
            },
            {
              "v": {
                "v": "Pet Depredation",
                "l": "Pet Depredation"
              }
            },
            {
              "v": {
                "v": "Unknown Mortality",
                "l": "Unknown Mortality"
              }
            },
            {
              "v": {
                "v": "Natural Mortality",
                "l": "Natural Mortality"
              }
            },
            {
              "v": {
                "v": "Human Conflict",
                "l": "Human Conflict"
              }
            },
            {
              "v": {
                "v": "In town (natural mort)",
                "l": "In town (natural mort)"
              }
            },
            {
              "v": {
                "v": "Encounter",
                "l": "Encounter"
              }
            },
            {
              "v": {
                "v": "Hunter Harvest",
                "l": "Hunter Harvest"
              }
            },
            {
              "v": {
                "v": "Shot by hunter",
                "l": "Shot by hunter"
              }
            },
            {
              "v": {
                "v": "Euthanized/Lisa Wolfe",
                "l": "Euthanized/Lisa Wolfe"
              }
            },
            {
              "v": {
                "v": "Hunter",
                "l": "Hunter"
              }
            },
            {
              "v": {
                "v": "Hunting",
                "l": "Hunting"
              }
            },
            {
              "v": {
                "v": "DWM Capture Mort",
                "l": "DWM Capture Mort"
              }
            },
            {
              "v": {
                "v": "Punctured intestine",
                "l": "Punctured intestine"
              }
            },
            {
              "v": {
                "v": "Intraspecific mortality",
                "l": "Intraspecific mortality"
              }
            },
            {
              "v": {
                "v": "Shot/Depredation",
                "l": "Shot/Depredation"
              }
            },
            {
              "v": {
                "v": "Unknown Mort.",
                "l": "Unknown Mort."
              }
            },
            {
              "v": {
                "v": "Shot/depredation",
                "l": "Shot/depredation"
              }
            },
            {
              "v": {
                "v": "Unknown mortality",
                "l": "Unknown mortality"
              }
            },
            {
              "v": {
                "v": "Shot",
                "l": "Shot"
              }
            },
            {
              "v": {
                "v": "Possible Intraspecific",
                "l": "Possible Intraspecific"
              }
            }
          ],
          "selectNumber": false,
          "selectDateTime": false,
          "selectBoolean": false,
          "omitBlank": false,
          "selectBlank": false,
          "omitError": false,
          "selectError": false
        }
      ],
      "mode": "record-based"
    },
    "starred": true
  },
  {
    "op": "core/row-removal",
    "description": "Remove rows",
    "engineConfig": {
      "facets": [
        {
          "type": "list",
          "name": "Status",
          "expression": "value",
          "columnName": "Status",
          "invert": false,
          "selection": [
            {
              "v": {
                "v": "Dead",
                "l": "Dead"
              }
            },
            {
              "v": {
                "v": "Unknown",
                "l": "Unknown"
              }
            },
            {
              "v": {
                "v": "Unknwon",
                "l": "Unknwon"
              }
            },
            {
              "v": {
                "v": "Uncollared",
                "l": "Uncollared"
              }
            },
            {
              "v": {
                "v": "Alive",
                "l": "Alive"
              }
            }
          ],
          "selectNumber": false,
          "selectDateTime": false,
          "selectBoolean": false,
          "omitBlank": false,
          "selectBlank": true,
          "omitError": false,
          "selectError": false
        },
        {
          "type": "list",
          "name": "Occurrence",
          "expression": "value",
          "columnName": "Occurrence",
          "invert": false,
          "selection": [
            {
              "v": {
                "v": "Livestock Depredation",
                "l": "Livestock Depredation"
              }
            },
            {
              "v": {
                "v": "Shot killing goat",
                "l": "Shot killing goat"
              }
            },
            {
              "v": {
                "v": "Shot/Hunter",
                "l": "Shot/Hunter"
              }
            },
            {
              "v": {
                "v": "Shot/hunter",
                "l": "Shot/hunter"
              }
            },
            {
              "v": {
                "v": "Intraspecific Mort",
                "l": "Intraspecific Mort"
              }
            },
            {
              "v": {
                "v": "Livestock depredation",
                "l": "Livestock depredation"
              }
            },
            {
              "v": {
                "v": "Found dead",
                "l": "Found dead"
              }
            },
            {
              "v": {
                "v": "Pet Depredation",
                "l": "Pet Depredation"
              }
            },
            {
              "v": {
                "v": "Unknown Mortality",
                "l": "Unknown Mortality"
              }
            },
            {
              "v": {
                "v": "Natural Mortality",
                "l": "Natural Mortality"
              }
            },
            {
              "v": {
                "v": "Human Conflict",
                "l": "Human Conflict"
              }
            },
            {
              "v": {
                "v": "In town (natural mort)",
                "l": "In town (natural mort)"
              }
            },
            {
              "v": {
                "v": "Encounter",
                "l": "Encounter"
              }
            },
            {
              "v": {
                "v": "Hunter Harvest",
                "l": "Hunter Harvest"
              }
            },
            {
              "v": {
                "v": "Shot by hunter",
                "l": "Shot by hunter"
              }
            },
            {
              "v": {
                "v": "Euthanized/Lisa Wolfe",
                "l": "Euthanized/Lisa Wolfe"
              }
            },
            {
              "v": {
                "v": "Hunter",
                "l": "Hunter"
              }
            },
            {
              "v": {
                "v": "Hunting",
                "l": "Hunting"
              }
            },
            {
              "v": {
                "v": "DWM Capture Mort",
                "l": "DWM Capture Mort"
              }
            },
            {
              "v": {
                "v": "Punctured intestine",
                "l": "Punctured intestine"
              }
            },
            {
              "v": {
                "v": "Intraspecific mortality",
                "l": "Intraspecific mortality"
              }
            },
            {
              "v": {
                "v": "Shot/Depredation",
                "l": "Shot/Depredation"
              }
            },
            {
              "v": {
                "v": "Unknown Mort.",
                "l": "Unknown Mort."
              }
            },
            {
              "v": {
                "v": "Shot/depredation",
                "l": "Shot/depredation"
              }
            },
            {
              "v": {
                "v": "Unknown mortality",
                "l": "Unknown mortality"
              }
            },
            {
              "v": {
                "v": "Shot",
                "l": "Shot"
              }
            },
            {
              "v": {
                "v": "Possible Intraspecific",
                "l": "Possible Intraspecific"
              }
            }
          ],
          "selectNumber": false,
          "selectDateTime": false,
          "selectBoolean": false,
          "omitBlank": false,
          "selectBlank": false,
          "omitError": false,
          "selectError": false
        }
      ],
      "mode": "record-based"
    }
  },
  {
    "op": "core/row-star",
    "description": "Star rows",
    "engineConfig": {
      "facets": [
        {
          "type": "list",
          "name": "Status",
          "expression": "value",
          "columnName": "Status",
          "invert": false,
          "selection": [
            {
              "v": {
                "v": "Dead",
                "l": "Dead"
              }
            },
            {
              "v": {
                "v": "Unknown",
                "l": "Unknown"
              }
            },
            {
              "v": {
                "v": "Unknwon",
                "l": "Unknwon"
              }
            },
            {
              "v": {
                "v": "Uncollared",
                "l": "Uncollared"
              }
            },
            {
              "v": {
                "v": "Alive",
                "l": "Alive"
              }
            }
          ],
          "selectNumber": false,
          "selectDateTime": false,
          "selectBoolean": false,
          "omitBlank": false,
          "selectBlank": true,
          "omitError": false,
          "selectError": false
        },
        {
          "type": "list",
          "name": "Occurrence",
          "expression": "value",
          "columnName": "Occurrence",
          "invert": false,
          "selection": [
            {
              "v": {
                "v": "Deer Kill/Shot",
                "l": "Deer Kill/Shot"
              }
            },
            {
              "v": {
                "v": "Depredation/Shot",
                "l": "Depredation/Shot"
              }
            },
            {
              "v": {
                "v": "Livestock Depredation",
                "l": "Livestock Depredation"
              }
            },
            {
              "v": {
                "v": "Shot killing goat",
                "l": "Shot killing goat"
              }
            },
            {
              "v": {
                "v": "Shot/Hunter",
                "l": "Shot/Hunter"
              }
            },
            {
              "v": {
                "v": "Shot/hunter",
                "l": "Shot/hunter"
              }
            },
            {
              "v": {
                "v": "Intraspecific Mort",
                "l": "Intraspecific Mort"
              }
            },
            {
              "v": {
                "v": "Livestock depredation",
                "l": "Livestock depredation"
              }
            },
            {
              "v": {
                "v": "Found dead",
                "l": "Found dead"
              }
            },
            {
              "v": {
                "v": "Pet Depredation",
                "l": "Pet Depredation"
              }
            },
            {
              "v": {
                "v": "Unknown Mortality",
                "l": "Unknown Mortality"
              }
            },
            {
              "v": {
                "v": "Natural Mortality",
                "l": "Natural Mortality"
              }
            },
            {
              "v": {
                "v": "Human Conflict",
                "l": "Human Conflict"
              }
            },
            {
              "v": {
                "v": "In town (natural mort)",
                "l": "In town (natural mort)"
              }
            },
            {
              "v": {
                "v": "Encounter",
                "l": "Encounter"
              }
            },
            {
              "v": {
                "v": "Hunter Harvest",
                "l": "Hunter Harvest"
              }
            },
            {
              "v": {
                "v": "Shot by hunter",
                "l": "Shot by hunter"
              }
            },
            {
              "v": {
                "v": "Euthanized/Lisa Wolfe",
                "l": "Euthanized/Lisa Wolfe"
              }
            },
            {
              "v": {
                "v": "Hunter",
                "l": "Hunter"
              }
            },
            {
              "v": {
                "v": "Hunting",
                "l": "Hunting"
              }
            },
            {
              "v": {
                "v": "DWM Capture Mort",
                "l": "DWM Capture Mort"
              }
            },
            {
              "v": {
                "v": "Punctured intestine",
                "l": "Punctured intestine"
              }
            },
            {
              "v": {
                "v": "Intraspecific mortality",
                "l": "Intraspecific mortality"
              }
            },
            {
              "v": {
                "v": "Shot/Depredation",
                "l": "Shot/Depredation"
              }
            },
            {
              "v": {
                "v": "Unknown Mort.",
                "l": "Unknown Mort."
              }
            },
            {
              "v": {
                "v": "Shot/depredation",
                "l": "Shot/depredation"
              }
            },
            {
              "v": {
                "v": "Unknown mortality",
                "l": "Unknown mortality"
              }
            },
            {
              "v": {
                "v": "Shot",
                "l": "Shot"
              }
            },
            {
              "v": {
                "v": "Possible Intraspecific",
                "l": "Possible Intraspecific"
              }
            }
          ],
          "selectNumber": false,
          "selectDateTime": false,
          "selectBoolean": false,
          "omitBlank": false,
          "selectBlank": false,
          "omitError": false,
          "selectError": false
        }
      ],
      "mode": "record-based"
    },
    "starred": true
  },
  {
    "op": "core/row-removal",
    "description": "Remove rows",
    "engineConfig": {
      "facets": [
        {
          "type": "list",
          "name": "Status",
          "expression": "value",
          "columnName": "Status",
          "invert": false,
          "selection": [
            {
              "v": {
                "v": "Dead",
                "l": "Dead"
              }
            },
            {
              "v": {
                "v": "Unknown",
                "l": "Unknown"
              }
            },
            {
              "v": {
                "v": "Unknwon",
                "l": "Unknwon"
              }
            },
            {
              "v": {
                "v": "Uncollared",
                "l": "Uncollared"
              }
            },
            {
              "v": {
                "v": "Alive",
                "l": "Alive"
              }
            }
          ],
          "selectNumber": false,
          "selectDateTime": false,
          "selectBoolean": false,
          "omitBlank": false,
          "selectBlank": true,
          "omitError": false,
          "selectError": false
        },
        {
          "type": "list",
          "name": "Occurrence",
          "expression": "value",
          "columnName": "Occurrence",
          "invert": false,
          "selection": [
            {
              "v": {
                "v": "Deer Kill/Shot",
                "l": "Deer Kill/Shot"
              }
            },
            {
              "v": {
                "v": "Depredation/Shot",
                "l": "Depredation/Shot"
              }
            },
            {
              "v": {
                "v": "Livestock Depredation",
                "l": "Livestock Depredation"
              }
            },
            {
              "v": {
                "v": "Shot killing goat",
                "l": "Shot killing goat"
              }
            },
            {
              "v": {
                "v": "Shot/Hunter",
                "l": "Shot/Hunter"
              }
            },
            {
              "v": {
                "v": "Shot/hunter",
                "l": "Shot/hunter"
              }
            },
            {
              "v": {
                "v": "Intraspecific Mort",
                "l": "Intraspecific Mort"
              }
            },
            {
              "v": {
                "v": "Livestock depredation",
                "l": "Livestock depredation"
              }
            },
            {
              "v": {
                "v": "Found dead",
                "l": "Found dead"
              }
            },
            {
              "v": {
                "v": "Pet Depredation",
                "l": "Pet Depredation"
              }
            },
            {
              "v": {
                "v": "Unknown Mortality",
                "l": "Unknown Mortality"
              }
            },
            {
              "v": {
                "v": "Natural Mortality",
                "l": "Natural Mortality"
              }
            },
            {
              "v": {
                "v": "Human Conflict",
                "l": "Human Conflict"
              }
            },
            {
              "v": {
                "v": "In town (natural mort)",
                "l": "In town (natural mort)"
              }
            },
            {
              "v": {
                "v": "Encounter",
                "l": "Encounter"
              }
            },
            {
              "v": {
                "v": "Hunter Harvest",
                "l": "Hunter Harvest"
              }
            },
            {
              "v": {
                "v": "Shot by hunter",
                "l": "Shot by hunter"
              }
            },
            {
              "v": {
                "v": "Euthanized/Lisa Wolfe",
                "l": "Euthanized/Lisa Wolfe"
              }
            },
            {
              "v": {
                "v": "Hunter",
                "l": "Hunter"
              }
            },
            {
              "v": {
                "v": "Hunting",
                "l": "Hunting"
              }
            },
            {
              "v": {
                "v": "DWM Capture Mort",
                "l": "DWM Capture Mort"
              }
            },
            {
              "v": {
                "v": "Punctured intestine",
                "l": "Punctured intestine"
              }
            },
            {
              "v": {
                "v": "Intraspecific mortality",
                "l": "Intraspecific mortality"
              }
            },
            {
              "v": {
                "v": "Shot/Depredation",
                "l": "Shot/Depredation"
              }
            },
            {
              "v": {
                "v": "Unknown Mort.",
                "l": "Unknown Mort."
              }
            },
            {
              "v": {
                "v": "Shot/depredation",
                "l": "Shot/depredation"
              }
            },
            {
              "v": {
                "v": "Unknown mortality",
                "l": "Unknown mortality"
              }
            },
            {
              "v": {
                "v": "Shot",
                "l": "Shot"
              }
            },
            {
              "v": {
                "v": "Possible Intraspecific",
                "l": "Possible Intraspecific"
              }
            }
          ],
          "selectNumber": false,
          "selectDateTime": false,
          "selectBoolean": false,
          "omitBlank": false,
          "selectBlank": false,
          "omitError": false,
          "selectError": false
        }
      ],
      "mode": "record-based"
    }
  }
]
```
## Florida Black Bear Roadkill Data

### Before 

[Black_Bear_Roadkill.xlsx](https://github.com/amckennafoster/flattenedfauna/files/3148288/Black_Bear_Roadkill.xlsx)


### After 

[FloridaBlackBearbyDate_clean.xlsx](https://github.com/amckennafoster/flattenedfauna/files/3148281/FloridaBlackBearbyDate_clean.xlsx)

### Documentation (JSON)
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
  },
  {
    "op": "core/text-transform",
    "description": "Text transform on cells in column Black_Bear_Roadkill using expression grel:value + \", \" + cells[\"Column\"].value",
    "engineConfig": {
      "facets": [],
      "mode": "row-based"
    },
    "columnName": "Black_Bear_Roadkill",
    "expression": "grel:value + \", \" + cells[\"Column\"].value",
    "onError": "keep-original",
    "repeat": false,
    "repeatCount": 10
  },
  {
    "op": "core/column-removal",
    "description": "Remove column Column",
    "columnName": "Column"
  }
]
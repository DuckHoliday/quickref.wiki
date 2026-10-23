
{
  "$schema": "https://github.io",
  "description": "Programmatic Sysmon Process Tree using Vega",
  "width": 800,
  "height": 500,
  "padding": 5,

  "data": [
    {
      "name": "tree_data",
      // 1. Query your Sysmon data index
      "url": {
        "%context%": true,
        "%timefield%": "@timestamp",
        "index": "winlogbeat-*", 
        "body": {
          "size": 100,
          "query": {
            "term": { "event.code": "1" }
          },
          "_source": ["process.name", "process.parent.name"]
        }
      },
      // 2. Flatten the Elasticsearch hits array
      "format": {
        "property": "hits.hits"
      },
      // 3. Transform the flat log hits into a parent-child hierarchy
      "transform": [
        {
          "type": "formula",
          "as": "id",
          "expr": "datum._source.process.name"
        },
        {
          "type": "formula",
          "as": "parent",
          "expr": "datum._source.process.parent.name"
        },
        {
          "type": "stratify",
          "id": "id",
          "parent": "parent"
        },
        {
          "type": "tree",
          "method": "tidy",
          "size": [{"signal": "height"}, {"signal": "width - 100"}],
          "as": ["y", "x", "depth", "children"]
        }
      ]
    },
    {
      "name": "links",
      "source": "tree_data",
      "transform": [
        { "type": "treelinks" },
        {
          "type": "linkpath",
          "orient": "horizontal",
          "shape": "diagonal"
        }
      ]
    }
  ],

  "scales": [
    {
      "name": "color",
      "type": "ordinal",
      "range": {"scheme": "tabular"}
    }
  ],

  "marks": [
    {
      "type": "path",
      "from": {"data": "links"},
      "encode": {
        "update": {
          "path": {"field": "path"},
          "stroke": {"value": "#ccc"},
          "strokeWidth": {"value": 1.5}
        }
      }
    },
    {
      "type": "symbol",
      "from": {"data": "tree_data"},
      "encode": {
        "enter": {
          "size": {"value": 200}
        },
        "update": {
          "x": {"field": "x"},
          "y": {"field": "y"},
          "fill": {"scale": "color", "field": "depth"}
        }
      }
    },
    {
      "type": "text",
      "from": {"data": "tree_data"},
      "encode": {
        "enter": {
          "text": {"field": "id"},
          "fontSize": {"value": 11},
          "baseline": {"value": "middle"}
        },
        "update": {
          "x": {"field": "x"},
          "y": {"field": "y"},
          "dx": {"signal": "datum.children ? -12 : 12"},
          "align": {"signal": "datum.children ? 'right' : 'left'"}
        }
      }
    }
  ]
}

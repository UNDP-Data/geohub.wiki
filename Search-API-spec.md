# API spec

## Database design

The database design is shown as following figure.

![](https://github.com/UNDP-Data/geohub-cli/blob/main/docs/geohub-database-erd.png)

There are three main tables for searching.

- dataset = `dataset` table is to manage all files (or collection if it is STAC source). The URL of a file should be unique in the entire table.
- storage = `storage` means a storage container which has datasets. For instance, Azure Blob containers, STAC, martin and pg_tileserv.
- tag = `tag` table manages all keys and values for dataset and storage.

The following two tables link between dataset/storage and tag table.

- `dataset_tag` = links between dataset and tag table
- `storage_tag` = links between storage and tag table

Using this data structure, every dataset or storage can have multiple tags.

## Data preparation

The data for searching can be imported by [geohub-cli](https://github.com/UNDP-Data/geohub-cli) module.

## `/Datasets` api

- Path =  `/datasets`
- Query params
 - query = free text to search in `name`, `description` and `tag value`.
   - AND search is `aaa and bbb`
   - OR search is `aaa or bbb`
   - If queried text contains space like 'water quality', query='water quality' should be used with single quatation.
 - storage_id = you can also filter by directly storage_id
 - bbox = you can filter the data by bounding box (minx, miny, maxx, maxy)
 - limit = default is 10
 - offset = default is 0
 - {key}={value} e.g., sdg_goal=1 to filter where tag key is `sdg_goal` and value is 1. If multiple key/value are set, it will filter by OR operator. if you want to filter by SDG1 and 2, you can query like '&sdg_goal=1&sdg_goal=2'

Example: 

http://localhost:5173/datasets?limit=10&offset=0&sdg_goal=1&query=kenya&bbox=35.26,-1.058,40.473,1.968&storage_id= da3cd4ffd3ac844db37bf1f87e2fc200

<details>
<summary>Response</summary>

```json
{
   "type":"FeatureCollection",
   "features":[
      {
         "type":"Feature",
         "geometry":{
            "type":"Polygon",
            "coordinates":[
               [
                  [
                     33.908859253,
                     -4.681666114
                  ],
                  [
                     41.897901571,
                     -4.681666114
                  ],
                  [
                     41.897901571,
                     5.02194894
                  ],
                  [
                     33.908859253,
                     5.02194894
                  ],
                  [
                     33.908859253,
                     -4.681666114
                  ]
               ]
            ]
         },
         "properties":{
            "id":"54109d38ff201802bc8ab7de5f8ad27d",
            "storage_id":"da3cd4ffd3ac844db37bf1f87e2fc200",
            "url":"https://undpngddlsgeohubdev01.blob.core.windows.net/end-poverty/Poverty/Kenya_2008/Multidimentionalpoverty_Uncertain_Kenya_2008.tif",
            "name":"Multidimentionalpoverty Uncertain Kenya 2008",
            "description":"2008 estimates of the proportion of people per grid square living in poverty, as defined by the Multidimensional Poverty Index with uncertainty dataset showing 95% credible intervals.",
            "is_raster":true,
            "source":"WorldPop",
            "license":"",
            "createdat":"2022-04-29T16:51:49+00:00",
            "updatedat":"2022-10-08T16:12:42+00:00",
            "tags":[
               {
                  "key":"granularity",
                  "value":"Subnational"
               },
               {
                  "key":"resolution",
                  "value":"1km"
               },
               {
                  "key":"sdg_target",
                  "value":"poverty"
               },
               {
                  "key":"theme",
                  "value":"Poverty"
               },
               {
                  "key":"year_value",
                  "value":"2008"
               },
               {
                  "key":"extent",
                  "value":"Kenya"
               },
               {
                  "key":"sdg_goal",
                  "value":"1"
               }
            ]
         }
      },
      {
         "type":"Feature",
         "geometry":{
            "type":"Polygon",
            "coordinates":[
               [
                  [
                     33.908859253,
                     -4.681666114
                  ],
                  [
                     41.897901571,
                     -4.681666114
                  ],
                  [
                     41.897901571,
                     5.02194894
                  ],
                  [
                     33.908859253,
                     5.02194894
                  ],
                  [
                     33.908859253,
                     -4.681666114
                  ]
               ]
            ]
         },
         "properties":{
            "id":"f526a8ac9e4943a21872bb16bce78931",
            "storage_id":"da3cd4ffd3ac844db37bf1f87e2fc200",
            "url":"https://undpngddlsgeohubdev01.blob.core.windows.net/end-poverty/Poverty/Kenya_2008/Multidimentionalpoverty__Kenya_2008.tif",
            "name":"Multidimentionalpoverty  Kenya 2008",
            "description":"2008 estimates of the proportion of people per grid square living in poverty, as defined by the Multidimensional Poverty Index",
            "is_raster":true,
            "source":"WorldPop",
            "license":"",
            "createdat":"2022-04-29T16:51:55+00:00",
            "updatedat":"2022-10-08T16:12:40+00:00",
            "tags":[
               {
                  "key":"granularity",
                  "value":"Subnational"
               },
               {
                  "key":"resolution",
                  "value":"1km"
               },
               {
                  "key":"sdg_target",
                  "value":"poverty"
               },
               {
                  "key":"theme",
                  "value":"Poverty"
               },
               {
                  "key":"year_value",
                  "value":"2008"
               },
               {
                  "key":"extent",
                  "value":"Kenya"
               },
               {
                  "key":"sdg_goal",
                  "value":"1"
               }
            ]
         }
      }
   ],
   "links":[
      {
         "rel":"root",
         "type":"application/json",
         "href":"https://dev.undpgeohub.org/datasets"
      },
      {
         "rel":"self",
         "type":"application/json",
         "href":"https://dev.undpgeohub.org/datasets?limit=10&offset=0&sdg_goal=1&query=kenya&bbox=35.26,-1.058,40.473,1.968&storage_id=da3cd4ffd3ac844db37bf1f87e2fc200"
      },
      {
         "rel":"next",
         "type":"application/json",
         "href":"https://dev.undpgeohub.org/datasets?limit=10&offset=10&sdg_goal=1&query=kenya&bbox=35.26%2C-1.058%2C40.473%2C1.968&storage_id=da3cd4ffd3ac844db37bf1f87e2fc200"
      }
   ]
}
```

</details>

This API returns the result as GeoJSON feature collection format and it contains `links` property at the bottom.

The links will have the following patterns.

- self = URL for the query itself
- root = URL origin for this API
- next = URL for next page
- previous = URL for previous page

You can use `next` or `previous` links to implement paging feature.

## `/storages` api

- Path =  `/storages`
- Query params
  - query = free text to search in `label` and `description`.
     AND search is `aaa and bbb`
     OR search is `aaa or bbb`
     If queried text contains space like 'water quality', query='water quality' should be used with single quatation.
  - {key}={value} e.g., type=stac to filter where tag key is 'type' and value is 'stac'. If multiple key/value are set, it will filter by OR operator. if you want to filter by SDG1 and 2, you can query like '&sdg=1&sdg=2'. 'keyword', 'type' and 'sdg' are available for key value.

This api can return the list of storages which contain datasets.

- simple query for label and description

e.g., `/storages?query=water`

<details>
<summary>Response</summary>

```json
[
   {
      "id":"2f31bec71330239301ae3e8f5817b022",
      "name":"clean-water-and-sanitation",
      "url":"https://undpngddlsgeohubdev01.blob.core.windows.net/clean-water-and-sanitation",
      "label":"Clean Water and Sanitation",
      "description":"This bucket contains data related to SDG 6",
      "icon":"fa-solid fa-faucet-drip",
      "tags":[
         {
            "key":"sdg",
            "value":"6"
         },
         {
            "key":"keyword",
            "value":"Clean water"
         },
         {
            "key":"keyword",
            "value":"Access to water"
         },
         {
            "key":"keyword",
            "value":"Sanitation"
         },
         {
            "key":"keyword",
            "value":"Wetlands"
         }
      ]
   },
   {
      "id":"b28dad7d72040c04462474847653b031",
      "name":"life-below-water",
      "url":"https://undpngddlsgeohubdev01.blob.core.windows.net/life-below-water",
      "label":"Life Below Water",
      "description":"This bucket contains data related to SDG 14.",
      "icon":"fa-solid fa-fish-fins",
      "tags":[
         {
            "key":"sdg",
            "value":"14"
         },
         {
            "key":"keyword",
            "value":"Conservation"
         },
         {
            "key":"keyword",
            "value":"Protected areas"
         },
         {
            "key":"keyword",
            "value":"Marine"
         },
         {
            "key":"keyword",
            "value":"Pollution"
         },
         {
            "key":"keyword",
            "value":"Fisheries"
         },
         {
            "key":"keyword",
            "value":"Coastal ecosystems"
         },
         {
            "key":"keyword",
            "value":"Corals"
         },
         {
            "key":"keyword",
            "value":"Mangroves"
         },
         {
            "key":"keyword",
            "value":"Sea law"
         }
      ]
   }
]
```
</details>

- query by SDG

e.g., `/storages?sdg=6`

<details>
<summary>Response</summary>

```json
[
   {
      "id":"2f31bec71330239301ae3e8f5817b022",
      "name":"clean-water-and-sanitation",
      "url":"https://undpngddlsgeohubdev01.blob.core.windows.net/clean-water-and-sanitation",
      "label":"Clean Water and Sanitation",
      "description":"This bucket contains data related to SDG 6",
      "icon":"fa-solid fa-faucet-drip",
      "tags":[
         {
            "key":"sdg",
            "value":"6"
         },
         {
            "key":"keyword",
            "value":"Clean water"
         },
         {
            "key":"keyword",
            "value":"Access to water"
         },
         {
            "key":"keyword",
            "value":"Sanitation"
         },
         {
            "key":"keyword",
            "value":"Wetlands"
         }
      ]
   }
]
```
</details>

- query only STAC or martin or pg_tileserv

You can query `type={stac|martin|pgtileserv}

e.g., `/storages?type=stac`

<details>
<summary>Response</summary>

```json
[
   {
      "id":"e4a64c2670e5c39ef223645735e25fd8",
      "name":"earth-search",
      "url":"https://earth-search.aws.element84.com/v0",
      "label":"Earth Search",
      "description":"A STAC API of AWS Public Datasets powered by stac-server",
      "icon":"/stac.png",
      "tags":[
         {
            "key":"type",
            "value":"stac"
         }
      ]
   },
   {
      "id":"52d5eaa5a76a19a78fac2f6db4c1bce9",
      "name":"microsoft-pc",
      "url":"https://planetarycomputer.microsoft.com/api/stac/v1",
      "label":"Microsoft Planetary Computer STAC API",
      "description":"Searchable spatiotemporal metadata describing Earth science datasets hosted by the Microsoft Planetary Computer",
      "icon":"/stac.png",
      "tags":[
         {
            "key":"type",
            "value":"stac"
         }
      ]
   }
]
```
</details>

- query by other tags

`keyword={keyword}` is available to query.

e.g., `/storages?keyword=water`

## `/tags` api

- Path =  `/tags`
- Query params
  - key = only filter by key name. if it is not specified, all values will be returned

This API can return the list of available tags. If you simply query by `/tags`, it returns all tags. You can also filter a key value to list available tags.

For example, you can just query the list of SDG number by `/tags?key=sdg_goal`.

<details>
<summary>Response</summary>

```json
{
   "sdg_goal":[
      "1",
      "10",
      "11",
      "12",
      "13",
      "14",
      "15",
      "16",
      "17",
      "2",
      "3",
      "4",
      "5",
      "6",
      "7",
      "8",
      "9"
   ]
}
```

</details>




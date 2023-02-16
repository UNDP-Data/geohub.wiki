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

## API specification

GeoHub's API spec is documented in swagger, available [here](https://dev.undpgeohub.org/api/docs/index.html)





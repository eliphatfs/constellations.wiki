To make S3 more convenient (`rclone` is known to have big issues with big directories), I made the S3 Explorer.

<img width="1087" alt="image" src="https://github.com/eliphatfs/constellations/assets/23738781/ab1f8f59-694a-43d6-8f60-bbd40c82586d">

## Usage

Install requirements:

`pip install boto3`

The code is shipped in a single file [here](https://github.com/eliphatfs/constellations/blob/main/s3_explorer.py). Download the script.

The script reads `AWS_ENDPOINT_URL`, `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` from the environment.

After setting these up, run `python s3_explorer.py <bucket-name>` and navigate to [http://127.0.0.1:9092](http://127.0.0.1:9092).

If you need to specify a custom ca bundle (e.g., `weka.crt`), set with the `AWS_CA_BUNDLE` environment.

## Features

+ Super fast pagination with super large directories.
+ Filtering in directory with prefixes.
+ Multi-threaded reverse proxy. You can easily view HTML contents that refer relative paths without the need to make buckets public.
+ Create temporary share links for files with one-click that authorizes downloading files. The default expiration time is 600 seconds (10 minutes). You can change this by changing the `exp=600` parameter in the `/share` URL (not the returned URL).

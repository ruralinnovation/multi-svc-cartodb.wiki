This is a guide to using an AWS CloudFront Distribution to serve the static assets that live in `public/assets` in the CartoDB Rails app, which are created by running `bundle exec grunt` in the root of the `cartodb` checkout.

1. **Create an S3 bucket to hold the asset files**, and act as an origin for the CloudFront distribution
    1. In S3, create a bucket with the following settings:
        * 'Block all public access': unchecked (bucket must be public)
    1. Once the bucket is created, give it a bucket policy which allows public access to its resources (replacing `YOUR_BUCKET_NAME` as appropriate in the following policy):
    
        ```JSON
        {
            "Version": "2012-10-17",
            "Statement": [
                {
                    "Effect": "Allow",
                    "Principal": "*",
                    "Action": "s3:GetObject",
                    "Resource": "arn:aws:s3:::YOUR_BUCKET_NAME/*"
                }
            ]
        }        
        ```
        
    1. Under the 'CORS configuration' tab, give the bucket a CORS configuration like the below:
    
        ```XML
        <?xml version="1.0" encoding="UTF-8"?>
        <CORSConfiguration xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
        <CORSRule>
            <AllowedOrigin>*</AllowedOrigin>
            <AllowedMethod>GET</AllowedMethod>
            <MaxAgeSeconds>3000</MaxAgeSeconds>
            <AllowedHeader>Authorization</AllowedHeader>
        </CORSRule>
        </CORSConfiguration>        
        ```
        
    1. Make sure whatever AWS credentials you use for the AWS CLI have write permissions to the bucket via IAM.
        
1. **Export the assets folder from a running container**
    1. In a running cluster, get a shell on the `cartodb` instance with `docker-compose exec cartodb /bin/bash`, then do the following to create a tarball of the public assets folder:
    
        ```bash
        cd /carto/cartodb/public
        tar -czvf carto_assets.tar.gz ./assets
        mv ./carto_assets.tar.gz /tmp
        exit
        ```
        
    1. Having returned to the host machine, you can now copy the tar file off off the container, then decompress it:
    
        ```bash
        docker cp cartodb:/tmp/carto_assets.tar.gz .
        tar -xzvf carto_assets.tar.gz
        mkdir YOUR_BUCKET_NAME
        mv ./assets YOUR_BUCKET_NAME
        ```
        
1. **Sync the local folder to the S3 bucket** You should now have a folder on your local machine with the same name as your S3 bucket (this isn't required, it just makes it slightly easier to remember). Run the following command to sync the assets to the bucket:
    
    ```bash
    aws s3 sync ./YOUR_BUCKET_NAME s3://YOUR_BUCKET_NAME
    ```
    
1. Your S3 bucket should now have one folder in its root, just named `assets`.
1. **Create a CloudFront distribution** to serve the static assets
    1. In the CloudFront console, create a distribution with the following settings:
        * Origin Domain Name: choose your S3 bucket from the dropdown
        * Viewer Protocol Policy: 'Redirect HTTP to HTTPS'
        * Allowed HTTP Methods: 'GET, HEAD, OPTIONS'
        * Cached HTTP Methods: check 'OPTIONS'
        * Cache Based on Selected Request Headers: Whitelist
        * Whitelist Headers: Use the 'Add >>' button on the following:
            * `Access-Control-Request-Headers`
            * `Access-Control-Request-Method`
            * `Origin`
        * Compress Objects Automatically: Yes
    1. Make any other selections that make sense for your distribution
    1. Create the distribution
    1. Once the distribution is active, you should copy the cloudfront.net domain name
1. **Alter the `app_config.yml` file to use the CDN**
    1. In the `app_config.yml` file, you will need to add the domain name of your CloudFront distribution to the following settings:
        * `app_assets.asset_host` (format is `"//example.com"`)
        * `cors_enabled_hosts` (add the domain as a string list item)
1. **Restart the Carto Rails server**
    1. Find the process of the running server by getting a shell on the `cartodb` container and doing `ps aux | grep thin`
    1. Kill the process
    1. Start a new server process with 
    
        ```bash
        RAILS_ENV=$CARTO_ENV bundle exec thin start --threaded -p 3000 -a 0.0.0.0 --threadpool-size 5 &
        ```
        
To test that you've successfully updated the server to use the CDN, create a map, make it public, and load the link. In the browser's web inspector you should be able to view your list of sources, and see that the static assets are being served from the CDN.
### Nginx Rewrite Rules

To optimize your URLs for better readability and SEO purposes, you can transform URLs of the format `example.com/public/?query=/user/123` to `example.com/user/123`. Follow the steps below to create the necessary Nginx rewrite rules.

1. **Modify your Nginx configuration file**: Typically located at `/etc/nginx/sites-available/`.

    ```nginx
    server {
        listen 80;
        server_name example.com;

        root /path/to/your/project; # Replace with your actual project path
        index index.php index.html index.htm;

        location / {
            try_files $uri $uri/ /public/index.php?$query_string;
        }

        # Universal rewrite rule to redirect all URLs to the query parameter
        location / {
            rewrite ^/(.*)$ /public/index.php?query=/$1 last;
        }

        location ~ \.php$ {
            include snippets/fastcgi-php.conf;
            fastcgi_pass unix:/var/run/php/php8.1-fpm.sock;
            fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
            include fastcgi_params;
        }

        location ~ /\.ht {
            deny all;
        }
    }
    ```
2. **Explanation of changes**:

    ```nginx
    location / {
        rewrite ^/(.*)$ /public/index.php?query=/$1 last;
    }
    ```
    This rule takes any URL path and rewrites it to append the path as a query parameter, passing it to `public/index.php`.

3. **Deploy the changes**:
    - Save the modified configuration file.
    - Restart Nginx to apply the changes:

    ```bash
    sudo systemctl restart nginx
    ```

4. **Verify**:
    Access `http://example.com/test/123` and ensure it is being rewritten to `http://example.com/public/index.php?query=/test/123`.
# img-bi static content
First you need to install node, bower, grunt-cli, and npm.

Before running grunt.
Modify the name, clearnet, i2p, & tor fields in the config.json to whatever value is appropriate for your local install

Then you can run.

    npm install
    bower install
    grunt

When running grunt if you receive an error regarding fontforge and switching engines. You can do so by modifying ``Gruntfile.js`` and adding ``engine: 'node'`` in the ``webfont`` under ``options``

    webfont: {
      icons: {
        src: [
          'bower_components/awesome-uni.font/src/svg/spinner.svg',
          'bower_components/awesome-uni.font/src/svg/mail.svg',
          'bower_components/awesome-uni.font/src/svg/key.svg',
          'bower_components/awesome-uni.font/src/svg/github-circled.svg',
          'bower_components/awesome-uni.font/src/svg/spinner.svg',
          'bower_components/awesome-uni.font/src/svg/twitter.svg',
          'bower_components/awesome-uni.font/src/svg/link.svg'
        ],
        dest: 'build/font',
        destCss: 'tmp',
        options: {
          hashes: false,
          syntax: 'bootstrap',
          htmlDemo: false,
          relativeFontPath: '../font',
          engine: 'node'
        }
      }
    }

Static content will be located in the ``build`` directory after you run ``grunt`` successfully.

# img-bi.api content

After you define a download directory, create a ``thumb`` folder inside.

Example Apache Config:

    SocketPath /tmp/fcgidsock
    SharememPath /tmp/fcgid_shm
    <VirtualHost *:80>
      ServerName example.com
      ErrorLog logs/example.com-error_log
      CustomLog logs/example.com-access_log common

      RewriteEngine On
      RewriteCond %{HTTPS} off
      RewriteRule (.*) https://%{HTTP_HOST}%{REQUEST_URI}

      <IfModule mod_security2.c>
        SecRuleEngine Off
      </IfModule>
    </VirtualHost>

    <VirtualHost *:443>
      ServerName example.com
      ErrorLog logs/example.com-error_log
      CustomLog logs/example.com-access_log common
      DocumentRoot /path/to/static/content/build/
      FcgidMaxRequestLen 20971520

      SSLEngine On
      SSLCertificateFile    /path/to/certificate.crt
      SSLCertificateKeyFile /path/to/certificate.key
      SSLCACertificateFile  /path/to/certificate.CA.crt

      Alias /api "/path/to/imgbi/api/"
      Alias /download "/path/to/download/folder/"
      Alias / "/path/to/static/content/build/"

      <Directory "/path/to/static/content/build/">
        Require all granted
        AllowOverride None
        Options -ExecCGI
        SetHandler None
      </Directory>
      <Directory "/path/to/imgbi/api/">
        Require all granted
        SetHandler fcgid-script
        Options +ExecCGI
        AllowOverride None
        RewriteEngine on
        RewriteBase /
        RewriteCond %{REQUEST_URI} !^/icons
        RewriteCond %{REQUEST_URI} !^/favicon.ico$
        RewriteCond %{REQUEST_URI} !^(/.*)+code.py/
        RewriteRule ^(.*)$ api/code.py/%{REQUEST_URI} [PT]
      </Directory>

      <IfModule mod_security2.c>
        SecRuleEngine Off
      </IfModule>

    </VirtualHost>

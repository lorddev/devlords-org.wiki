To convert the Markdown document to HTML using [DocumentUp](http://documentup.com), issue the following command from the shell:

    $ curl -X POST --data-urlencode content@README.md --data name='devlords-org' -d theme=v1 \
    http://documentup.com/compiled > index.html && open index.html

"Releases" will be packaged in HTML and PDF format.
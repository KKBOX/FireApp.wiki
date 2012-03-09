1. put [this file](https://gist.github.com/1873755) to `compass_project_path/http_servlet_handler.rb`
1. create `something.html.php`, write some php code
1. open `http://127.0.0.1:24680/something.html` you will see the page

```
module WEBrick
  module HTTPServlet
    class PhpHandler < AbstractServlet

      def initialize(server, name)
        super(server, name) if( server )
        @root_path = Compass.configuration.project_path
        @script_filename = name
      end 

      ##  
      # Handles GET requests

      def do_GET(req, res)
        begin
          res.body = parse(req, res)
          res['content-type'] ||= 
            HTTPUtils::mime_type(@script_filename, @config[:MimeTypes])
        rescue StandardError => ex
          raise
        rescue Exception => ex
          @logger.error(ex)
          raise HTTPStatus::InternalServerError, ex.message
        end 
      end 

      ##  
      # Handles POST requests

      alias do_POST do_GET

      def parse(req, res)
        %x{php #{@script_filename}}
      end
    end
  end
end
WEBrick::HTTPServlet::FileHandler.add_handler("php",  WEBrick::HTTPServlet::PhpHandler)
```
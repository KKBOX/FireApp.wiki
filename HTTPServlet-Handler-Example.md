## Fire.app 1.6 and Above

1. Save [this file](https://gist.github.com/4316564) to `http_servlet_handler.rb`, and put it in your project's root folder
1. create `something.html.php`, write some php code
1. open `http://127.0.0.1:24680/something.php` you will see the page

```
class PHPHandler 
  def initialize(app)  
    @app = app  
  end  

  def call(env) 
    if env["PATH_INFO"] =~ /\.php$/
      php_path =  env["PATH_INFO"][1..-1]
      body = %x{php #{php_path}}
      [200, {"Content-Type" => "text/html"}, [body]]
    else
      status, headers, body = @app.call(env)
      [status, headers, body]
    end 
  end  
end

use PHPHandler
```

## Fire.app 1.2~1.5

1. Save [this file](https://gist.github.com/2943448) to `http_servlet_handler.rb`, and put it in your project's root folder
1. create `something.html.php`, write some php code
1. open `http://127.0.0.1:24680/something.php` you will see the page

```
class PHPHandler 
  def initialize(app)  
    @app = app  
  end  

  def call(env) 
    if env["PATH_INFO"] =~ /\.php$/
      php_path =  env["PATH_INFO"][1..-1]
      body = %x{php #{php_path}}
      [200, {"Content-Type" => "text/html"}, body]
    else
      status, headers, body = @app.call(env)
      [status, headers, body]
    end 
  end  
end

use PHPHandler
```

## Before Fire.app 1.2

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
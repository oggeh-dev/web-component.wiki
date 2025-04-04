# Search Results

Our web component can handle forms out-of-the-box if you configure a router (_see [Router](https://github.com/oggeh-dev/web-component/wiki/Router)_). The search results shall be returned as a list instead. You're expected to use the data property `data-oggeh-repeat` instead of the [Repeat Template](https://github.com/oggeh-dev/web-component/wiki/Repeat).

## Example:
```html
<oggeh-content get="search-results">
  <template id="oggeh-container">
    <!--Start Blog area-->                                                                                 
    <section id="news-area">
      <div class="container">
        <div class="row">
          <!--Start blog post-->
          <div class="col-lg-9 col-md-8 col-sm-12 col-xs-12">
            <div class="blog-post">
              <!--Start single blog post-->
              <div data-oggeh-repeat class="single-blog-post">
                <div class="img-holder">
                    <div class="overlay">
                      <div class="box">
                        <div class="content">
                          <a href="/{{ page | is(page_key) }}{{ article | is(timestamp) }}/{{ page_key | timestamp }}">Read more</a>
                        </div>
                      </div>
                    </div>
                </div>
                <div class="text-holder">
                  <a href="/{{ page | is(page_key) }}{{ article | is(timestamp) }}/{{ page_key | timestamp }}">
                    <h2 class="blog-title">
                      {{ subject }}
                    </h2>
                  </a>
                  <div class="text">
                    <p>{{ header }} </p>
                  </div>
                </div> 
              </div>
              <!--End single blog post-->   
            </div>
          </div>
          <!--End blog post-->                           
        </div>
      </div>
    </section>                                  
    <!--End Blog area--> 
  </template>
</oggeh-content>
```

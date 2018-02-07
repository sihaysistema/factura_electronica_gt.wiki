The idea of this application is to prevent the problems created by pre-printed standard forms, where one is legally obligated to print the invoice data.

Customers will want specific formatting anyway, so some previous work we had done is relevant to this topic.

Jinja is a templating engine. It allows users to format data with full unicode support, with Python, CSS and HTML.
![Python](assets/2018-card-python.png  =60)
![HTML](assets/2018-card-html5.png  =60)
![CSS](assets/2018-card-css5.png  =60)
![Jinja](assets/2018-card-jinja.png  =60)
<img src="assets/2018-card-python.png" alt="Python Logo" style="width: 200px;"/>
<img src="assets/2018-card-html5.png" alt="HTML Logo" style="width: 200px;"/>
<img src="assets/2018-card-css5.png" alt="CSS Logo" style="width: 200px;"/>
<img src="assets/2018-card-jinja.png" alt="Jinja Logo" style="width: 200px;"/>
In ERPNext, the user can define print templates in HTML and CSS with Jinja templating for Server-side rendering.  The HTML allows the user control of which kind of elements appear on a printable page. CSS helps define styles for wide usage in the HTML page that will be rendered. This example / tutorial will let you merge all the necessary data on the page leveraging the power of Jinja by enabling the insertion of previously defined variables, whose specific values are called when rendering the document to serve it or output. The beauty of it is that it is easily mixed with an HTML (or other) document.

In our particular case having Jinja available in a print format allows us to pull data from the DocType being printed, and beyond.

# ## Synopsis Squared²
The original synopsis is [here](http://jinja.pocoo.org/docs/2.10/templates/#synopsis)
Jinja depends on four main components. We will be using the first three.

* Statements  {% ... %}
* Expressions {{ ... }}
* Comments {# ... #}
* Line Statements #  ... ##

# Anatomy of a Jinja Template
The template we will be describing here is for a wide page printing

#


https://discuss.erpnext.com/t/designing-print-format-for-pre-printed-papers/20273

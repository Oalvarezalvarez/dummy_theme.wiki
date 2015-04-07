Para instalar un tema (en este caso el dummy) hay que situarse en la carpeta donde está el green odoo:
 
> cd runtime
> cd python
> python-oe.exe ..\..\source\odoo.py scaffold -t theme "Dummy Theme" ..\..\source\addons

Esto creará una carpeta dentro de addons que contiene diferentes archivos que definen el estilo y el tema en si.

Empezaremos por crear un nuevo template. Entramos en el archivo pages.xml a través de la ruta:

odoo/addons/theme_dummy/views/pages.xml

Y una vez dentro le pegamos este trozo de código:

<template id="website.hello" name="Homepage" page="True">
    <t t-call="website.layout">
        <div id="wrap" class="oe_structure oe_empty">
        </div>
    </t>
</template>

IMPORTANTE: Hay que comentar snippets.xml y options.xml para que solo acceda a pages.xml

Ahora es necesario encender el servidor y lanzar el siguiente comando para actualizarlo

./odoo.py -u dummy_theme

Si entramos en http://localhost:8069/page/hello y, si no nos da algún error, vamos bien por ahora.

-Editando el contenido


En este paso vamos a editar el contenido. Le añadimos un título y una frase como contenido del template:

<template id="website.hello" name="Homepage" page="True">
    <t t-call="website.layout">
        <div id="wrap" class="oe_structure oe_empty">
            <section>
                <div class="container">
                    <div class="row">
                        <h1>This is Your Content</h1>
                        <p>Isn't amazing to edit everything inline?</p>
                        <hr/>
                    </div>
                </div>
            </section>
        </div>
    </t>
</template>

De esta forma al abrir nuestra página en http://localhost:8069/page/hello nos aparecerá un titulo (This is Your Content)  y otra frase debajo (Isn't amazing to edit everything inline?)
El siguiente paso es añadirle color. Buscamos la carpeta style y dentro habrá un archivo custom.css. En él ponemos esto:
h1 {
    color: #215487;
}
span {
    border: 2px solid black;
    background-color: #eee;
}
IMPORTANTE: El código hay que pasarlo a .css y copiarlo en un custom.css que debemos crear para que se apliquen los cambios
A continuación añadimos este código a pages.xml
<template id="dummy_theme_asset" name="website assete for Dummy theme" inherit_id="website.theme">
    <xpath expr="." position="inside">
        <link rel="stylesheet" href="/dummy_theme/static/style/custom.css"/>
    </xpath>
</template>

De esta forma la página usará el archivo .css que creamos antes y mostrará lo que le pusimos dentro.
A continuación añadimos una nueva seccion en pages.xml. Con esto nos aparecerá en la página ‘Blue it’ a la izquierda y Green that’ a la derecha; en azul y verde respectivamente:
<section>
    <div class="container">
        <div class="row">
            <div class="alert alert-primary" role="alert">
                <a href="#" class="alert-link">...</a>
            </div>
            <div class="col-md-6 bg-blue">
                <h2>BLUE it!</h2>
            </div>
            <div class="col-md-6 bg-green">
                <h2>GREEN THAT!</h2>
            </div>
        </div>
    </div>
</section>




Ahora vamos a lo interno, el snippet. Abrimos el archivo llamado __openerp__.py
{
    'name': 'Dummy Theme',
    'description': 'Dummy Theme',
    'category': 'Website',
    'version': '1.0',
    'author': 'OpenERP SA',
    'depends': ['website'],
    'data': [
        'views/snippets.xml',
    ],
    'application': True,
}
En la carpeta views (odoo/addons/theme_learn/views) creamos un xml y lo llamamos snnipets.xml. Dentro ponemos esto para darle una estructura y añadirle una imagen:
<template id="snippets" inherit_id="website.snippets" name="Clean Theme snippets">
  <xpath expr="//div[@id='snippet_structure']" position="inside">
  </xpath>
</template>
<xpath expr="//div[@id='snippet_structure']" position="inside">
    <div>
        <div class="oe_snippet_thumbnail">
            <img class="oe_snippet_thumbnail_img" src="/theme_Dummy/static/img/blocks/block_title.png"/>
            <span class="oe_snippet_thumbnail_title">SNIP IT!</span>
        </div>
    </div>
</xpath>
Y a continuación le añadimos este código con la clase oe_snippet_body donde irá sus elementos.
<xpath expr="//div[@id='snippet_structure']" position="inside">
    <div>
        <div class="oe_snippet_thumbnail">
            <img class="oe_snippet_thumbnail_img" src="/theme_Dummy/static/img/blocks/block_title.png"/>
            <span class="oe_snippet_thumbnail_title">SNIP IT!</span>
        </div>

        <section class="oe_snippet_body fw_categories">
            <div class="container">
                <div class="row">
                </div>
            </div>
        </section>
    </div>
</xpath>
<div class="col-md-12 text-center mt32 mb32">
    <h2>A great Title</h2>
    <h3 class="text-muted ">And a great subtitle too</h3>
    <p>Lorem ipsum dolor sit amet, consectetuer adipiscing elit, sed diam nonummy nibh euismod tincidunt ut laoreet dolore magna aliquam erat volutpat. </p>
</div>

Para mostrar las imagenes es necesario pegarlas en odoo/addons/theme_dummy/static/img
y en custom.less ponemos este código:

@img-01: url("../img/img-boy.png");
.dummy-boy { background-image: @img-01; }

@img-02: url("../img/img-girl.png");
.dummy-girl { background-image: @img-02; }

Y por último sustituímos lo que hay en pages.xml por esto: 
<div class="row">
    <div class="col-md-12 text-center mt32 mb32">
        <h2 class="options_simple_snippet">A great Title, prmize</h2>
        <h3 class="text-muted">And a great subtilte too</h3>
        <p>Lorem ipsum dolor sit amet, consectetuer adipiscing elit, sed diam nonummy nibh euismod tincidunt ut laoreet dolore magna aliquam erat volutpat. </p>
        <div class="dummy-boy"></div>
        <div class="dummy-girl"></div>
    </div>
</div>
De esta forma ya tendremos el tema costruído.

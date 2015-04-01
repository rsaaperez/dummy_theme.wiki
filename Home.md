#Crear tema en Odoo:

Usaremos la herramienta de generación de un tema básico (SCAFFOLD) pero añadimos el parámetro theme.
Con la línea de comandos situado en la carpeta source de Odoo ejecutamos el siguiente comando:

    ..\runtime\python\python-oe.exe odoo.py scaffold -t theme "Dummy Theme" addons

Esto crea una carpeta llamada dummy_theme dentro de la carpeta addons que contiene los módulos de Odoo que hayamos creado ahí. Dentro de la carpeta dummy_theme se generaron los archivos básicos de un módulo:

    addons/dummy_theme
    |-- __init__.py
    |-- __openerp__.py
    |-- static
    |   `-- style
    |       `-- custom.css
    `-- views
        |-- options.xml
        |-- pages.xml
        `-- snippets.xml

theme_dummy/views/pages.xml

    <openerp>
      <data>
        <template id="dummy_theme_asset" name="website assete for Dummy theme" inherit_id="website.theme">
        <xpath expr="." position="inside">
            <link rel="stylesheet" href="/dummy_theme/static/style/custom.css"/>
        </xpath>
    </template>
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
                <section>
        <div class="container">
            <div class="row">
                <div class="alert alert-primary" role="alert">
                    <a href="#" class="alert-link">dummylink</a>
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
            </div>
        </t>
    </template>
    <record id="hello_menu" model="website.menu">
        <field name="name">Hello</field>
        <field name="url">/page/hello</field>
        <field name="parent_id" ref="website.main_menu"/>
        <field name="sequence" type="int">20</field>
    </record>
    </data>
    </openerp>

theme_dummy/\__openerp__.py

    {
        # Theme information
        'name': "Dummy Theme",
        'description': """
        """,
        'category': 'Theme',
        'version': '2.0',
        'depends': ['website'],
    
        # templates, pages, and snippets
        'data': [
            'views/pages.xml',
            #'views/options.xml',
            #'views/snippets.xml',
        ],
    
        # Your information
        'author': "Your Company",
        'website': "",
        'application':True,
    }

theme_dummy/static/style/custom.css (Crear este archivo)

    h1 {
      color: #215487;
    }
    span {
      border: 2px solid black;
      background-color: #eee;
    }
    #wrapwrap {
         background-color: #222;
         width: 80%;
         margin: 0 auto;
    }
    .bg-blue {
      background: #3498db;
    }
    .bg-green {
      background: #2ecc71;
    }
    .h2 {
      color: white;
    }

Con esto aparecerá en el frontend una nueva sección en el menú que pone Hello, al entrar aparece el contenido de template con el estilo css asignado.

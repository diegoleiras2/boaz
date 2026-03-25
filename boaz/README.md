# Boaz Participações — Site Institucional

Site institucional da Boaz Participações desenvolvido com Flask + Materialize CSS.

## Estrutura do Projeto

```
boaz/
├── app.py                  # Aplicação Flask principal
├── requirements.txt        # Dependências Python
├── static/
│   ├── css/
│   │   └── style.css       # Estilos customizados (Design System Boaz)
│   └── js/
│       └── main.js         # JavaScript: animações, nav, formulário
└── templates/
    ├── base.html           # Template base (nav + footer)
    ├── index.html          # Página inicial
    ├── sobre.html          # Sobre a holding
    ├── servicos.html       # Hub de serviços (3 empresas)
    ├── blog.html           # Blog com filtros por categoria
    └── contato.html        # Formulário de contato
```

## Instalação

```bash
# 1. Entre na pasta do projeto
cd boaz

# 2. Crie um ambiente virtual
python -m venv venv
source venv/bin/activate       # Linux/Mac
venv\Scripts\activate          # Windows

# 3. Instale as dependências
pip install -r requirements.txt

# 4. Execute o servidor
python app.py
```

O site estará disponível em: http://127.0.0.1:5000

## Páginas

| Rota         | Página              |
|--------------|---------------------|
| `/`          | Página Inicial      |
| `/sobre`     | Sobre a Holding     |
| `/servicos`  | Hub de Serviços     |
| `/blog`      | Blog & Insights     |
| `/contato`   | Contato             |

## Design System

- **Cores principais**: Navy `#101828` · Gold `#C9A84C` · Off-white `#F7F5F0`
- **Fontes**: Syne (display/títulos) · DM Sans (corpo/texto)
- **Framework CSS**: Materialize 1.0.0
- **Estilo**: Minimal · Premium · Corporativo

## Próximos Passos

- [ ] Substituir textos Lorem Ipsum pelo conteúdo real
- [ ] Configurar envio de e-mail no formulário de contato (Flask-Mail)
- [ ] Integrar CMS ou banco de dados para o blog
- [ ] Adicionar fotos reais da equipe e escritório
- [ ] Configurar domínio e deploy (ex: Gunicorn + Nginx)

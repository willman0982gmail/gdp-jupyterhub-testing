
# Create elyra virtual environment
```shell
cd ~/gdp
rm -rf elyra_venv
python -m venv elyra_venv
source elyra_venv/bin/activate

python -m pip install --upgrade pip
python -m pip uninstall jupyterlab-lsp jupyterlab-python-file jupyterlab-git jupyterlab elyra
python -m pip install --upgrade 'jupyterlab==4.4.9' 'jupyterlab-git==0.52.0' 'jupyterlab-lsp==5.1.0' 'elyra==4.1.1'
jupyter server extension enable jupyterlab_git --sys-prefix
jupyter server extension enable jupyterlab_lsp --sys-prefix
jupyter server extension enable elyra --sys-prefix
jupyter lab build
jupyter lab

pip freeze > ~/gdp/elyra-requirements.txt

```

# Create amphi virtual environment
```shell
cd ~/gdp
rm -rf amphi_venv
python -m venv amphi_venv
source amphi_venv/bin/activate

python -m pip install --upgrade pip
python -m pip uninstall jupyterlab-amphi jupyterlab-lsp jupyterlab-git jupyterlab
python -m pip install --upgrade 'jupyterlab==4.4.9' 'jupyterlab-git==0.52.0' 'jupyterlab-lsp==5.1.0' 'jupyterlab-amphi==0.9.7'
jupyter server extension enable jupyterlab_git --sys-prefix
jupyter server extension enable jupyterlab_lsp --sys-prefix
jupyter server extension enable jupyterlab_amphi --sys-prefix
jupyter lab build
jupyter lab

pip freeze > ~/gdp/amphi-requirements.txt


```

# Create jupyterlab-sql-editor virtual environment

```shell
cd ~/gdp
rm -rf sql_editor_venv
python -m venv sql_editor_venv
source sql_editor_venv/bin/activate

python -m pip install --upgrade pip
python -m pip uninstall jupyterlab-sql-editor jupyterlab-lsp jupyterlab-git jupyterlab
python -m pip install --upgrade 'jupyterlab==4.4.9' 'jupyterlab-git==0.52.0' 'jupyterlab-lsp==5.1.0' 'jupyterlab-sql-editor[all]==1.9.2'
jupyter server extension enable jupyterlab_git --sys-prefix
jupyter server extension enable jupyterlab_lsp --sys-prefix
jupyter server extension enable jupyterlab_sql_editor --sys-prefix
jupyter lab build
jupyter lab

pip freeze > ~/gdp/sql-editor-requirements.txt

```

# Create voila virtual environment

```shell
cd ~/gdp
rm -rf voila_venv
python -m venv voila_venv
source voila_venv/bin/activate

python -m pip install --upgrade pip
python -m pip uninstall jupyterlab jupyterlab-git jupyterlab-lsp voila pandas matplotlib folium ipywidgets plotly dotenv psycopg2-binary seaborn
python -m pip install --upgrade 'jupyterlab==4.4.9' 'jupyterlab-git==0.52.0' 'jupyterlab-lsp==5.1.0' 'voila==0.5.12' 'pandas' 'matplotlib' 'folium' 'ipywidgets' 'plotly' 'dotenv' 'psycopg2-binary' 'seaborn'
jupyter server extension enable jupyterlab_git --sys-prefix
jupyter server extension enable jupyterlab_lsp --sys-prefix
jupyter server extension enable voila_server --sys-prefix
jupyter lab build
jupyter lab

pip freeze > ~/gdp/voila-requirements.txt

```




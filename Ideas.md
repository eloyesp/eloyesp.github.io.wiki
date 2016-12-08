Este es el lugar dónde voy a agregar ideas rápidas que se me van ocurriendo,
los drafts son demaciado lentos.

## Usar npm para instalar gemas

La idea es que los formatos no son tan distintos, así que se podría armar un script para traducir el gemspec en un package.json.

El problema grave a resolver es el del path, ya que las gemas serían instaladas en node_modules/@rubygems/... y habría que ver como hacer que require busque ahí... las ideas que se me ocurren son:

- hacer un symlink (mediante un postinstall).
- 

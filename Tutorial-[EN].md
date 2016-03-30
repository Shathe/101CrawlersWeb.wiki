First of all, is creating the configuration file acording to [this specification](https://github.com/Shathe/101CrawlersWeb/wiki/Especificaci%C3%B3n-del-fichero-de-configuraci%C3%B3n-yaml)


For example:


`
dockerOS:
  name: ubuntu
  version: 14.04

crawlSystem:
    name: nutch
    version: 1.9
    seeds:
      - https://eina.unizar.es/
      - http://www.unizar.es/
    rounds: 2
    infoCrawled: text
    queueMode: byHost

    #I don't need any optional configuration

`


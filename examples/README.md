# examples/

Coloque aqui PDFs de exemplo para testar o programa.

## Executar com os exemplos

```bash
# Análise básica de um PDF de exemplo
python ../pdf-fontmap.py exemplo.pdf saida/ -L 0

# Análise de estilo completo com destaque de outliers
python ../pdf-fontmap.py exemplo.pdf saida/ -L 1 --overlay-spans 5
```

Os resultados serão salvos em `saida/pag-N/` com overlays, histogramas e relatório PDF.

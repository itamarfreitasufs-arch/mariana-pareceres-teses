# Mariana — Parecer crítico de tese ou dissertação em História | Critical review of History theses

Skill para emitir **parecer crítico de tese ou dissertação em História** a partir de um PDF. Cada ponto do parecer traz página, trecho literal e identificador (M-001, M-002...). A skill devolve também uma cópia do PDF com destaques coloridos e uma legenda de cores.

Concepção do protocolo: Itamar Freitas. Contribuição (v1.3, legenda de cores obrigatória nas entregas): Laupa Carla Pimentel Gomes da Silva. Versão experimental. O julgamento final é do parecerista humano.

Parte do [IAEduca](https://iaeduca.online/), tarefa "Avaliar".

## Para quem serve

Pareceristas e membros de banca, orientadores e estudantes que querem examinar uma tese ou dissertação em PDF com texto selecionável.

## Como usar

1. Forneça ao assistente o `SKILL.md` e o PDF.
2. Peça o parecer. Exemplo: "Use Mariana para emitir o parecer crítico desta dissertação. Cite página e trecho literal em cada ponto."
3. O script confere que cada trecho existe na página indicada e grava o PDF marcado.

## Conteúdo

- `SKILL.md`: instruções operacionais.
- `references/protocolo.md`: protocolo completo (v1.3), com a estrutura de 14 partes do parecer e o padrão de evidência.
- `scripts/anotar_e_verificar.py`: verifica os trechos e grava o PDF marcado.

## Uso do script

```
pip install pdfplumber pypdf reportlab   # reportlab só para --legenda
python3 scripts/anotar_e_verificar.py tese.pdf registro.json tese_marcada.pdf --offset 0 --legenda
python3 scripts/anotar_e_verificar.py tese.pdf registro.json --so-verificar
```

O formato do `registro.json` está no cabeçalho do script.

## Limites

A skill não substitui a leitura da tese. A verificação prova que o trecho existe na página, não que a interpretação está certa. PDFs digitalizados sem texto não são marcados. Não envie textos de terceiros sem autorização.

## Autoria e licença

© 2026 Itamar Freitas. Protocolo e documentação sob [CC BY 4.0](LICENSE.md): compartilhar e adaptar é permitido com atribuição e indicação de alterações.

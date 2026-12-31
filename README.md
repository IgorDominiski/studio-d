# Studio D Hair Extension

Site do salão Studio D, no Shopping La Plage, em Guarujá.

É uma página só (`index.html`) com as imagens em `img/`. Não precisa instalar nem compilar nada: abra o `index.html` no navegador.

## Onde mudar

Tudo fica no `<script>` do `index.html`:

- `SALAO`: WhatsApp, Instagram, horários e feriados
- `POR_TAMANHO` e `FIXOS`: serviços, preços e duração
- `GRUPOS`: como os serviços aparecem no agendamento
- `MESES`: até quantos meses à frente dá para agendar
- `PRODUTOS`: produtos em 3D

## Publicar

Na Vercel, importe este repositório com o preset **Other**, sem comando de build. Cada push na `main` atualiza o site.

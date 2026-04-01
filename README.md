## Como usar

A Gemini API Key é inserida pelo próprio usuário na interface antes de fazer o upload.

1. Abra o `index.html` em um navegador
2. Cole sua **Gemini API Key** no campo indicado
3. Clique em **Começar Upload** e selecione um vídeo
4. Aguarde a transcrição ser processada pelo Cloudinary
5. A IA vai analisar o conteúdo e o clipe viral será exibido automaticamente

## Estrutura do projeto

```
clipmaker/
└── index.html   # Aplicação completa (single-file)
```

## Observações

- O tempo de espera pela transcrição pode variar conforme a duração do vídeo (até ~60 segundos)
- O clipe gerado tem entre **30 e 60 segundos**, conforme instrução enviada ao modelo
- O recorte é feito via parâmetros de URL do Cloudinary, sem necessidade de processar o vídeo localmente

## Licença

Foi criado para fins educacionais e de demonstração.
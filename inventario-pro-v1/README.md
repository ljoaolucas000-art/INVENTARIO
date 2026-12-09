# InventárioPro — nova versão

PWA mobile-first para inventário operacional.

## Recursos desta versão
- Painel de progresso e pendências.
- Cadastro de materiais com quantidade sistêmica e endereço oficial único.
- Endereços físicos complementares associados ao mesmo material.
- Contagem por endereço físico.
- Divergências calculadas pela soma da última contagem válida de cada endereço.
- Recontagem vinculada à contagem anterior; a nova medição substitui o valor efetivo daquele endereço, sem somar duplicado.
- Histórico e trilha de auditoria.
- Backup JSON completo e restauração validada.
- Exportação de relatório Excel.
- Migração inicial dos dados antigos da chave `localStorage` `inv1` para IndexedDB.
- PWA instalável e cache offline dos arquivos da aplicação.

## Instalação
Publique todos os arquivos no mesmo diretório em hospedagem HTTPS. Abra o endereço no navegador e instale o PWA pelo menu do navegador.

## Dados e segurança
Os dados ficam no IndexedDB do navegador/dispositivo. Isso não equivale a sincronização em nuvem. Exporte backups JSON regularmente e guarde-os em local externo. A integração direta com Google Drive ainda não está implementada.

## Migração
Na primeira inicialização, se o banco IndexedDB estiver vazio e existir a chave `inv1`, a aplicação importa os materiais e contagens antigos. Os registros antigos são preservados como histórico. Para materiais/endereço com mais de uma contagem antiga, a última por data/ordem passa a ser a contagem efetiva daquele endereço.

## Validação
Versão inicial de desenvolvimento. Testar em cópia dos dados antes de usar como base operacional definitiva.

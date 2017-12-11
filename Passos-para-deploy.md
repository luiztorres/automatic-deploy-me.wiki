Crie uma branch apartir de development com o padrão: release/{version}, ex: release/v1.1.
Altere os campos versionCode e versionName no AndroidManifest.xml e o arquivo changelog(deploy/changelog.txt), ele será usado para atualizar tanto a descrição na google play, como o changelog de release no github.
Após isso, crie um pull request para a branch de deploy desejada(beta/production).
O deploy será realizado e seus passos notificados no canal Rexpense(Notificações) no HipChat. 
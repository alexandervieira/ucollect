<p align="center">
  <img src="images/infnet.png" width="150" >
</p>

<h3 align="center">INSTITUTO INFNET</h3>

<p align="center">
  <strong>GRADUAÇÃO ENGENHARIA DE COMPUTAÇÃO</strong>
  <br>
  <strong>DESENVOLVIMENTO ANDROID</strong>
  <br>
  <strong>2019</strong>
</p>

<p align="right">
  <strong>ALEXANDER VIEIRA DA SILVA</strong>
</p>

## Índice

- [Índice](#índice)
- [Começo rápido](#começo-rápido)
- [Cenário atual](#cenário-atual)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Começo rápido (desenvolvimento)](#começo-rápido-desenvolvimento)
  - [Pré-requisitos](#pré-requisitos)
  - [Execução](#execução)
- [Erros e solicitações de recursos](#erros-e-solicitações-de-recursos)
- [Contribuição](#contribuição)
- [Criador](#criador)
- [Agradecimentos](#agradecimentos)
- [Direitos e licença](#direitos-e-licença)

## Começo rápido

**Projeto acadêmico**

uCollect — Aplicativo móvel Android para gerenciamento de coleta de lixo eletrônico, desenvolvido em Kotlin. Trabalho acadêmico de conclusão de curso na área de Desenvolvimento Android.

**Stack utilizada**

- Android SDK (compileSdkVersion 29, minSdkVersion 17, targetSdkVersion 29)
- Kotlin 1.3.31
- Android Gradle Plugin 3.4.1
- Firebase (Auth, Database, Firestore, Storage, Core)
- Google Maps (play-services-maps 17.0.0)
- Google Play Services Location (17.0.0)
- Facebook Android SDK (5.5.1) — login social
- AndroidX (AppCompat, Core KTX, ConstraintLayout, Lifecycle ViewModel/LiveData, Navigation, RecyclerView, CardView)
- Material Components (1.0.0)
- Google Services Gradle Plugin (4.3.2)
- Arquitetura MVVM (Model-View-ViewModel) com Repositório

## Cenário atual

Projeto acadêmico de aplicativo móvel para gestão de coleta seletiva de resíduos eletrônicos. O usuário pode cadastrar itens de lixo eletrônico (resíduos) com foto, descrição e localização; visualizar empresas de reciclagem cadastradas no mapa; e realizar doações para essas empresas. O app utiliza Firebase Authentication para login (incluindo login social via Facebook), Firebase Realtime Database/Firestore para persistência de dados, Google Maps para exibição de empresas e resíduos no mapa, e Google Play Services Location para geolocalização. A arquitetura segue o padrão MVVM com separação em camadas de domínio (modelos), infraestrutura (repositórios Firebase) e apresentação (atividades, fragmentos, ViewModels e adaptadores).

## Estrutura do repositório

Veja como navegar entre pastas aqui:

```text
ucollect/
   ├── app/
   │    ├── src/
   │    │    ├── main/
   │    │    │    ├── java/br/edu/infnet/ucollect/
   │    │    │    │    ├── dominio/
   │    │    │    │    │    └── modelos/
   │    │    │    │    │         ├── Usuario.kt
   │    │    │    │    │         ├── Residuo.kt
   │    │    │    │    │         └── Empresa.kt
   │    │    │    │    ├── infraestrutura/
   │    │    │    │    │    └── repositorios/
   │    │    │    │    │         ├── ResiduoRepository.kt  (Firebase Realtime Database)
   │    │    │    │    │         └── EmpresaRepository.kt  (Lista estática de empresas)
   │    │    │    │    ├── apresentacao/
   │    │    │    │    │    ├── activities/
   │    │    │    │    │    │    ├── MainActivity.kt
   │    │    │    │    │    │    ├── LoginActivity.kt
   │    │    │    │    │    │    ├── LoginExternoActivity.kt
   │    │    │    │    │    │    ├── RegistroActivity.kt
   │    │    │    │    │    │    ├── EmailFormActivity.kt
   │    │    │    │    │    │    ├── AdicionarObjetoActivity.kt
   │    │    │    │    │    │    ├── ResiduoDetalhesActivity.kt
   │    │    │    │    │    │    └── MinhasDoacoesActivity.kt
   │    │    │    │    │    ├── fragmentos/
   │    │    │    │    │    │    ├── MapFragment.kt
   │    │    │    │    │    │    ├── EmpresasFragment.kt
   │    │    │    │    │    │    ├── ResiduosFragment.kt
   │    │    │    │    │    │    ├── PerfilFragment.kt
   │    │    │    │    │    │    ├── DetalhesEmpresaFragment.kt
   │    │    │    │    │    │    └── AtualizarEmpresaFragment.kt
   │    │    │    │    │    ├── adapters/
   │    │    │    │    │    │    ├── ResiduoAdapter.kt
   │    │    │    │    │    │    └── EmpresaAdapter.kt
   │    │    │    │    │    └── viewmodel/
   │    │    │    │    │         ├── ResiduoViewModel.kt
   │    │    │    │    │         └── EmpresaViewModel.kt
   │    │    │    │    └── utils/
   │    │    │    │         └── LocalizacaoUtil.kt
   │    │    │    └── res/
   │    │    │         ├── layout/
   │    │    │         │    ├── activity_main.xml
   │    │    │         │    ├── content_main.xml
   │    │    │         │    ├── activity_residuo_detalhes.xml
   │    │    │         │    └── ...
   │    │    │         ├── drawable/
   │    │    │         ├── mipmap-* (ícones do launcher)
   │    │    │         ├── menu/
   │    │    │         ├── values/
   │    │    │         │    ├── strings.xml
   │    │    │         │    ├── colors.xml
   │    │    │         │    ├── styles.xml
   │    │    │         │    ├── dimens.xml
   │    │    │         │    └── google_maps_api.xml
   │    │    │         └── icon_background.xml
   │    │    ├── AndroidManifest.xml
   │    │    └── google-services.json
   │    ├── build.gradle
   │    └── proguard-rules.pro
   ├── build.gradle
   ├── settings.gradle
   ├── gradle.properties
   ├── gradle/wrapper/
   │    ├── gradle-wrapper.properties
   │    └── gradle-wrapper.jar
   ├── gradlew / gradlew.bat
   ├── images/infnet.png                (logo Infnet)
   ├── .gitignore
   └── README.md
```

## Começo rápido (desenvolvimento)

### Pré-requisitos

- Android Studio (versão compatível com Android Gradle Plugin 3.4.1)
- SDK Android 29
- Conta no Firebase com projeto configurado (google-services.json)
- Conta no Facebook Developers (para login social)

### Execução

```bash
# Abra o projeto no Android Studio
# Sincronize as dependências do Gradle
# Configure o arquivo google-services.json no módulo app
# Execute em emulador ou dispositivo físico
```

## Erros e solicitações de recursos

Tem um bug ou uma solicitação de recurso? Abra um novo problema no repositório.

## Contribuição

Este é um projeto acadêmico individual. Contribuições externas não são esperadas.

## Criador

**Criador**

- Alexander Vieira da Silva

## Agradecimentos

Obrigado por consultar, divulgar ou contribuir.

## Direitos e licença

Código e documentação com copyright 2019 do autor.

Licenciado sob a MIT License. Veja o arquivo `LICENSE` para mais detalhes.

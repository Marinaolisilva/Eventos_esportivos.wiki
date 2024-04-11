# Aplivactivo de Eventos Esportivos

## Dados

<p> Nome: Maria Clara Souza de Lima; </p>
<p> Nome: Marina Oliveira da Silva; </p>
<p> Turma: 3° PI - DS </p>
<p> Orientador: Prof° Aline Brito; </p>
<p> Sobre o projeto: App com finalidade de praticar a programação em flutter. </p>

# Telas:
<p> Na tela 1, será apresentado os eventos semanais e dividos por tipos, nesse caso, diferentes tipos esportivos. Ao clicar em um ícone de tipos de evento poderá ter acesso a tela 2. </p>
<br>
<img src="img/tela_1.png">
<br>

<p> Na tela 2, será apresentado os locais dos eventos, com seus respectivos nomes e fotos. Para obter mais informações sobre cada evento, basta clicar em um dos ícones de eventos. </p>

<p> A tela 3 conterá as informações específicas de cada evento, e pode ser acessada através da tela 2. </p> 

<p> A tela 4 pode ser acessada atravé do ícone esquerdo da barra de navegação, e nela será apresentado mais informações sobre os eventos, e também sobre a cidade de São Paulo, além de falar mais sobre o aplicativo.</p>  

# Widgets:

## Slide:
<p> Na tela 1 terá o widget slide, no qual cria um controle deslizante, quando o estado do controle muda o widget chama o seu retorno. </p>
<p> Exemplo de aplicação em código:
import 'package:flutter/material.dart';

/// Flutter code sample for [Slider].

void main() => runApp(const SliderApp());

class SliderApp extends StatelessWidget {
  const SliderApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      theme: ThemeData(
        colorSchemeSeed: const Color(0xff6750a4),
        useMaterial3: true,
      ),
      home: const SliderExample(),
    );
  }
}

class SliderExample extends StatefulWidget {
  const SliderExample({super.key});

  @override
  State<SliderExample> createState() => _SliderExampleState();
}

class _SliderExampleState extends State<SliderExample> {
  double _currentSliderValue = 20;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Slider')),
      body: Slider(
        value: _currentSliderValue,
        max: 100,
        divisions: 5,
        label: _currentSliderValue.round().toString(),
        onChanged: (double value) {
          setState(() {
            _currentSliderValue = value;
          });
        },
      ),
    );
  }
}
</p>
<br>

## Image;
<p> Na tela 2 serão apresentadas imagens que no flutter são criadas através do widget "image" que apresenta uma imagem e suporta os formatos JPEG, PNG, GIF, animado, entre outras. </p>
<p> Exemplo de aplicação em código: 

@immutable
class CustomNetworkImage extends ImageProvider<Uri> {
  const CustomNetworkImage(this.url);

  final String url;

  @override
  Future<Uri> obtainKey(ImageConfiguration configuration) {
    final Uri result = Uri.parse(url).replace(
      queryParameters: <String, String>{
        'dpr': '${configuration.devicePixelRatio}',
        'locale': '${configuration.locale?.toLanguageTag()}',
        'platform': '${configuration.platform?.name}',
        'width': '${configuration.size?.width}',
        'height': '${configuration.size?.height}',
        'bidi': '${configuration.textDirection?.name}',
      },
    );
    return SynchronousFuture<Uri>(result);
  }

  static HttpClient get _httpClient {
    HttpClient? client;
    assert(() {
      if (debugNetworkImageHttpClientProvider != null) {
        client = debugNetworkImageHttpClientProvider!();
      }
      return true;
    }());
    return client ?? HttpClient()
      ..autoUncompress = false;
  }</p>
<br>



## Text:
<p>Nas telas 3 e 4 serão apresentados textos, que no Flutter são feitos através do widget text. Esse widget exibe e estabiliza textos, possibilitando que as aplicações mostrem textos, mensagens e títulos. 
Suas principais propriedades são:</p>
<ul>
   <li>	Data: O texto a ser exibido.</li>
   <li>	Style: Define o estilo do texto (fonte, tamanho, cor etc.).</li>
</ul>

<p> Exemplo de aplicação em código:
import 'package:flutter/material.dart';

void main() {
  runApp(MyApp());
}

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(
          title: Text('Meu App Flutter'),
        ),
        body: Center(
          child: Text(
            'Texto que será aplicado',
            style: TextStyle(
              fontSize: 24,
              fontWeight: FontWeight.bold,
              color: Colors.blue,
            ),
          ),
        ),
      ),
    );
  }
}
<br>

## ElevateButton
<p>Em todas as telas serão apresentados botões com imagens, que no Flutter podem ser  feitos através do elevatebutton. Esse widget adiciona botões elevados, que após serem pressionados mostram uma animação de click, além de possibilitar a colocação de uma imagem no mesmo. 
Suas principais propriedades são:</p>
<ul>
   <li>	child: Normalmente, o rótulo do botão.</li>
   <li>	clipBehavior : O conteúdo será recortado (ou não) de acordo com esta opção.</li>
   <li> habilitado Se o botão está ativado ou desativado. </li>
</ul>

<p> Exemplode aplicação em código: 
import 'package:flutter/material.dart';

/// Flutter code sample for [ElevatedButton].

void main() => runApp(const ElevatedButtonExampleApp());

class ElevatedButtonExampleApp extends StatelessWidget {
  const ElevatedButtonExampleApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(title: const Text('ElevatedButton Sample')),
        body: const ElevatedButtonExample(),
      ),
    );
  }
}

class ElevatedButtonExample extends StatefulWidget {
  const ElevatedButtonExample({super.key});

  @override
  State<ElevatedButtonExample> createState() => _ElevatedButtonExampleState();
}

class _ElevatedButtonExampleState extends State<ElevatedButtonExample> {
  @override
  Widget build(BuildContext context) {
    final ButtonStyle style =
        ElevatedButton.styleFrom(textStyle: const TextStyle(fontSize: 20));

    return Center(
      child: Column(
        mainAxisSize: MainAxisSize.min,
        children: <Widget>[
          ElevatedButton(
            style: style,
            onPressed: null,
            child: const Text('Disabled'),
          ),
          const SizedBox(height: 30),
          ElevatedButton(
            style: style,
            onPressed: () {},
            child: const Text('Enabled'),
          ),
        ],
      ),
    );
  }
}

</p>

<br>

# Referência bibliográficas
<p>Text widgets. Disponível em: <https://docs.flutter.dev/ui/widgets/text>. Acesso em: 8 abr. 2024.
Flutter | Textfield | Byte§apiens. Disponível em: <https://bytesapiens.com.br/tutoriais/desenvolvimento_mobile/flutter/textfield/>. Acesso em: 8 abr. 2024.</p>
<br>
<p>RIVAS, R. Welcome Screen com texto animado utilizando Flutter. Disponível em: <https://medium.com/@rodrigorivasdev/welcome-screen-com-texto-animado-utilizando-flutter-c9750066c5f1>. Acesso em: 8 abr. 2024.</p>
<br>
<p>Como estilizar o TextFormField no Flutter? – Blog – Lucas Baradel Marchiori. Disponível em: <https://blog.lucasbmarchiori.com.br/estilizando-seu-textformfield-flutter/>. Acesso em: 8 abr. 2024.</p>
<br>
<p>Flutter: Criando layouts com Center, Column e Row. Disponível em: <https://www.devmedia.com.br/flutter-criando-layouts-com-center-column-e-row/40743>. Acesso em: 8 abr. 2024.</p>
<br>
<p>Text class - widgets library - Dart API. Disponível em: <https://api.flutter.dev/flutter/widgets/Text-class.html>. Acesso em: 8 abr. 2024.
ElevatedButton class - material library - Dart API. Disponível em: <https://api.flutter.dev/flutter/material/ElevatedButton-class.html>.. Acesso em: 10 abr. 2024.</p>
<br>
<p>CLASSE de imagem. Disponível em: https://api.flutter.dev/flutter/widgets/Image-class.html. Acesso em: 09 abr. 2024.</p>
<br>

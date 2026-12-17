# XamDataGrid セルに表示されるテキストを折り返して表示する方法

XamDataGrid のセルに表示するテキストを、折り返して表示するサンプルです。
`TextField` の `TextWrapping` を `Wrap` にします。

詳しい解説は、KB 記事「[XamDataGrid セルに表示されるテキストを折り返して表示する方法](https://kb.jp.infragistics.com/?p=7238)」を参照してください。

## ポイント

- [MainWindow.xaml](KB7238-SampleApp1/MainWindow.xaml): 「抜粋」の `TextField` に `TextWrapping="Wrap"` を指定し、幅を 80 にしています。
- [MainWindowViewModel.cs](KB7238-SampleApp1/MainWindowViewModel.cs): 古典作品の抜粋のデータを作ります。

## 実行方法

Visual Studio でソリューション `KB7238-SampleApp1.sln` を開いて実行してください。
ターゲットフレームワークは .NET Framework 4.6.1 で、Infragistics WPF 21.1 のアセンブリ (`InfragisticsWPF4.DataPresenter.v21.1` など) を参照しています。リポジトリにはアセンブリを含めていないので、Infragistics WPF をインストールしてから参照を解決してください。作成時点の版のまま保存してあります。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。

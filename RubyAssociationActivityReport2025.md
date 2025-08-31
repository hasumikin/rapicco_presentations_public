---
duration: 1200
sprite: picochobishiba
font: go16
line_margin: 1
code_indent: 10
align: center
---

# *RA Report*
{font=go12}2025/8/28
{font=go12}@hasumikin

# *ANDPAD*
のほうから
来ました

# メモリ消費
mruby/c 小
mruby   大

# 仮説:
大アプリなら
{font=go12}mrubyが*高効率*

# キーポイント
Presym
{font=go12}Task Scheduler

# 結果
mruby/c 78KB
mruby  109KB

# ここまでが
{font=go12}*RubyKaigi 2025*
でした

# これからやる
{font=go12}mruby-compiler2
{font=go12}mruby-task

# {font=go12}mruby-compiler2
オレオレ
Compiler

# mruby-task
PicoRuby
から*移植*

# MICRORUBY
*安定化*
大作戦

# Rapicco
でかいアプリ
も動く？

# *mruby-eval2*
Prismなので
新規開発

# 次のページで
*LED点滅*します
（ドキドキ）

# evalデモ
```eval
Task.new do
  led = GPIO.new(16, GPIO::OUT)
  while true
    led.write(led.high? ? 0 : 1)
    sleep 1
  end
end
```

# PSG
（デモ）

# Ctrl-Z
jobs
in R2P2

# IRBも
Resume
（デモ）

# IRQ
（デモ）

# *mruby*
Office
Hour

# 次のページが
{color=cyan}最後です

# {scale=2 font=maru12}*おしまい*
```eval
# Radetzky Marsch
tracks = [
  '@0 T220 S0 M1200 L16 O4 g+rr8>f+8r8e2    |r4err8d2   | c+4.<brargrf+rer|L8 d rd rd4 ',
  '@0 T220 S0       L16 O4 d rr8>f+8r8e4<g4>|r4err8L4d<d|<g>e   <a  >c+   |L8<f+rf+rf+4',
  '@1 T220 S0       L4  O3 e2         r4<a  |d2    r4d  |<g>g   <a  >g    |L8<d rd rd4 '
]

driver = PSG::Driver.new(:mcp4922, copi: 15, sck: 14, cs: 13, ldac: 12)

driver.play_mml(tracks)
```


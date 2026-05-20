# 💰 App Calcula Salário

Um aplicativo Android para calcular reajuste salarial, permitindo ao usuário digitar seu salário e escolher entre diferentes percentuais de aumento (40%, 45% ou 50%) para visualizar o novo salário reajustado.

---

## 🎯 Objetivo do Aplicativo

Desenvolver uma aplicação Android que calcula automaticamente o salário reajustado de um funcionário, oferecendo três opções de percentual de aumento e exibindo o resultado de forma clara e imediata.

---

## ✨ Funcionalidades Principais

- ✅ **Entrada de Salário** - Campo EditText para digitar o salário atual
- ✅ **Escolha de Percentual** - RadioButton com opções de 40%, 45% e 50%
- ✅ **Cálculo Automático** - Calcula o novo salário com o aumento selecionado
- ✅ **Exibição de Resultado** - AlertDialog mostra o salário reajustado
- ✅ **Validação de Entrada** - Apenas valores numéricos são aceitos
- ✅ **Interface Intuitiva** - Design simples e fácil de usar

---

## 🧮 Regras de Negócio e Fórmulas

### Cálculo do Novo Salário

**Fórmula Geral:**
```
Novo Salário = Salário Atual + (Salário Atual × Percentual)
```

### Opções de Aumento

| Opção | Percentual | Fórmula | Exemplo |
|-------|-----------|--------|---------|
| **40%** | 0.40 | `Salário + (Salário × 0.40)` | R$ 1.000,00 → R$ 1.400,00 |
| **45%** | 0.45 | `Salário + (Salário × 0.45)` | R$ 1.000,00 → R$ 1.450,00 |
| **50%** | 0.50 | `Salário + (Salário × 0.50)` | R$ 1.000,00 → R$ 1.500,00 |

### Exemplos Práticos

**Exemplo 1: Aumento de 40%**
```
Salário Atual: R$ 2.000,00
Percentual: 40%
Cálculo: 2.000 + (2.000 × 0.40) = 2.000 + 800
Novo Salário: R$ 2.800,00
```

**Exemplo 2: Aumento de 45%**
```
Salário Atual: R$ 3.000,00
Percentual: 45%
Cálculo: 3.000 + (3.000 × 0.45) = 3.000 + 1.350
Novo Salário: R$ 4.350,00
```

**Exemplo 3: Aumento de 50%**
```
Salário Atual: R$ 1.500,00
Percentual: 50%
Cálculo: 1.500 + (1.500 × 0.50) = 1.500 + 750
Novo Salário: R$ 2.250,00
```

---

## 🏗️ Estrutura da Interface

### Layout Visual

```
┌──────────────────────────────────────┐
│   CÁLCULO DE AUMENTO SALARIAL        │
├──────────────────────────────────────┤
│                                      │
│  Salário Atual:                      │
│  ┌────────────────────────────────┐  │
│  │ [Digite o salário]             │  │
│  └────────────────────────────────┘  │
│                                      │
│  Escolha o percentual de aumento:   │
│  ┌────────────────────────────────┐  │
│  │ ◉ 40%                          │  │
│  │ ○ 45%                          │  │
│  │ ○ 50%                          │  │
│  └────────────────────────────────┘  │
│                                      │
│      [CALCULAR NOVO SALÁRIO]        │
│                                      │
└──────────────────────────────────────┘
```

### Componentes da Interface

| Componente | Tipo | Descrição | ID |
|-----------|------|-----------|-----|
| Título | TextView | "Cálculo de Aumento Salarial" | `tvTitulo` |
| Label Salário | TextView | "Salário Atual:" | `tvSalario` |
| Entrada Salário | EditText | Campo para digitar o salário | `edsalario` |
| Label Percentual | TextView | "Escolha o percentual:" | `tvOpcoes` |
| RadioGroup | RadioGroup | Agrupador de RadioButton | `rgopcoes` |
| RadioButton 40% | RadioButton | Opção de 40% | `rb40` |
| RadioButton 45% | RadioButton | Opção de 45% | `rb45` |
| RadioButton 50% | RadioButton | Opção de 50% | `rb50` |
| Botão | Button | Calcular novo salário | `btcalcular` |

---

## 💡 Como Funciona

### 1. Entrada de Dados

O usuário digita o salário atual no EditText:

```java
EditText edsalario = (EditText) findViewById(R.id.edsalario);
double salario = Double.parseDouble(edsalario.getText().toString());
```

**O que acontece:**
- `getText()` obtém o texto do EditText
- `toString()` converte para String
- `Double.parseDouble()` converte para número decimal

### 2. Seleção do Percentual

O usuário seleciona uma opção de aumento via RadioButton:

```java
RadioGroup rgopcoes = (RadioGroup) findViewById(R.id.rgopcoes);
int op = rgopcoes.getCheckedRadioButtonId();
```

**O que acontece:**
- `getCheckedRadioButtonId()` retorna o ID do RadioButton selecionado
- Apenas um RadioButton pode estar selecionado por vez

### 3. Cálculo do Novo Salário

Com base na opção escolhida, o sistema calcula:

```java
double novo_salario = 0;

if (op == R.id.rb40)
    novo_salario = salario + (salario * 0.4);
else if (op == R.id.rb45)
    novo_salario = salario + (salario * 0.45);
else
    novo_salario = salario + (salario * 0.5);
```

**O que acontece:**
- Verifica qual RadioButton está selecionado
- Aplica a fórmula correspondente
- Armazena o resultado em `novo_salario`

### 4. Exibição do Resultado

Um AlertDialog exibe o novo salário calculado:

```java
AlertDialog.Builder dialogo = new AlertDialog.Builder(SalarioActivity.this);
dialogo.setTitle("Novo salário");
dialogo.setMessage("Seu novo salário é: R$ " + String.format("%.2f", novo_salario));
dialogo.setNeutralButton("OK", null);
dialogo.show();
```

**O que aparece:**
- Título: "Novo salário"
- Mensagem com o valor formatado em R$
- Botão OK para fechar

---

## 🛠️ Tecnologias e Ferramentas

Para o desenvolvimento deste projeto, foram utilizadas:

- **Linguagem:** [Java](https://www.java.com/pt-BR/)
- **Layout:** XML (LinearLayout ou ConstraintLayout)
- **IDE:** [Android Studio](https://developer.android.com/studio)
- **Gerenciador de Dependências:** Gradle
- **API Mínima:** Android 4.0 (API 14)

---

## 📋 Requisitos do Projeto

### Configurações Iniciais

| Configuração | Valor |
|-------------|-------|
| Project Name | App Calcula Salário |
| Package Name | br.ulbra.appcalculasalario |
| Linguagem | Java |
| Minimum SDK | API 14 (Android 4.0) |
| Activity Name | SalarioActivity |
| Layout Name | activity_salario |

---

## 📁 Estrutura do Projeto

```
AppCalculaSalario/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/
│   │   │   │   └── br/ulbra/appcalculasalario/
│   │   │   │       └── SalarioActivity.java
│   │   │   └── res/
│   │   │       └── layout/
│   │   │           └── activity_salario.xml
│   └── build.gradle
└── README.md
```

---

## 📝 Código Completo

### activity_salario.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="16dp">

    <TextView
        android:id="@+id/tvTitulo"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Cálculo de Aumento Salarial"
        android:textSize="24sp"
        android:textStyle="bold"
        android:layout_marginBottom="32dp" />

    <TextView
        android:id="@+id/tvSalario"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Salário Atual (R$):"
        android:textSize="16sp"
        android:layout_marginBottom="8dp" />

    <EditText
        android:id="@+id/edsalario"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Digite seu salário"
        android:inputType="numberDecimal"
        android:layout_marginBottom="24dp" />

    <TextView
        android:id="@+id/tvOpcoes"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Escolha o percentual de aumento:"
        android:textSize="16sp"
        android:layout_marginBottom="12dp" />

    <RadioGroup
        android:id="@+id/rgopcoes"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginBottom="32dp">

        <RadioButton
            android:id="@+id/rb40"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="40%"
            android:checked="true" />

        <RadioButton
            android:id="@+id/rb45"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="45%" />

        <RadioButton
            android:id="@+id/rb50"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="50%" />

    </RadioGroup>

    <Button
        android:id="@+id/btcalcular"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Calcular Novo Salário"
        android:padding="16dp" />

</LinearLayout>
```

### SalarioActivity.java

```java
package br.ulbra.appcalculasalario;

import android.app.Activity;
import android.app.AlertDialog;
import android.os.Bundle;
import android.view.View;
import android.widget.Button;
import android.widget.EditText;
import android.widget.RadioGroup;

public class SalarioActivity extends Activity {
    
    RadioGroup rgopcoes;
    Button btcalcular;
    EditText edsalario;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_salario);

        // Vinculando os componentes
        edsalario = (EditText) findViewById(R.id.edsalario);
        rgopcoes = (RadioGroup) findViewById(R.id.rgopcoes);
        btcalcular = (Button) findViewById(R.id.btcalcular);

        // Implementando o evento de clique do botão
        btcalcular.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View arg0) {
                
                // Obtendo o salário digitado
                double salario = Double.parseDouble(edsalario.getText().toString());
                
                // Obtendo a opção selecionada
                int op = rgopcoes.getCheckedRadioButtonId();
                
                double novo_salario = 0;

                // Verificando qual percentual foi escolhido e calculando
                if (op == R.id.rb40)
                    novo_salario = salario + (salario * 0.4);
                else if (op == R.id.rb45)
                    novo_salario = salario + (salario * 0.45);
                else
                    novo_salario = salario + (salario * 0.5);

                // Exibindo o resultado em um diálogo
                AlertDialog.Builder dialogo = new AlertDialog.Builder(SalarioActivity.this);
                dialogo.setTitle("Novo salário");
                dialogo.setMessage("Seu novo salário é: R$ " + String.format("%.2f", novo_salario));
                dialogo.setNeutralButton("OK", null);
                dialogo.show();
            }
        });
    }
}
```

---

## 📚 Conceitos Principais

### RadioButton e RadioGroup

RadioButton é um componente de seleção exclusiva (apenas uma opção por vez):

```java
RadioGroup rgopcoes = (RadioGroup) findViewById(R.id.rgopcoes);
int op = rgopcoes.getCheckedRadioButtonId();
```

**Métodos úteis:**
- `getCheckedRadioButtonId()` - Retorna o ID do selecionado
- `setChecked(boolean)` - Define qual está selecionado
- `clearCheck()` - Desseleciona todas as opções

### EditText

Campo de entrada de texto que aceita números:

```java
EditText edsalario = (EditText) findViewById(R.id.edsalario);
String texto = edsalario.getText().toString();
double valor = Double.parseDouble(texto);
```

**Atributos XML:**
- `inputType="numberDecimal"` - Aceita números com vírgula
- `hint="..."` - Texto de dica
- `android:text="..."` - Texto padrão

### Conversão de Tipos

Transformar texto em número:

```java
// String para Double
String texto = "1000.50";
double valor = Double.parseDouble(texto);

// Formatar Double para String
double numero = 2500.75;
String formatado = String.format("%.2f", numero);
```

### Cálculo com Percentual

Aplicar percentual a um valor:

```java
double salario = 1000.00;
double percentual = 0.40; // 40%
double aumento = salario * percentual;
double novo_salario = salario + aumento;

// Ou em uma linha:
double novo_salario = salario + (salario * 0.40);
```

---

## 💡 Conceitos Aprendidos

Durante o desenvolvimento desta aplicação, aprendemos:

1. **EditText** - Campo de entrada de texto numérico
2. **RadioButton** - Componente de seleção exclusiva
3. **RadioGroup** - Agrupador de RadioButton
4. **Double.parseDouble()** - Conversão String → Double
5. **String.format()** - Formatação de números
6. **getCheckedRadioButtonId()** - Obter seleção
7. **Cálculo de Percentual** - Aplicar aumento salarial
8. **AlertDialog** - Exibição de resultados
9. **Eventos de Clique** - Manipulação de interações
10. **Validação de Entrada** - Aceitar apenas números

---

## 🚀 Como Executar

1. **Abra o Android Studio**
2. **Crie um novo projeto** chamado "App Calcula Salário"
3. **Crie a SalarioActivity** manualmente
4. **Copie o layout XML** para `activity_salario.xml`
5. **Copie o código Java** para `SalarioActivity.java`
6. **Compile o projeto** - Build > Rebuild Project
7. **Execute no emulador** - Run > Run 'app'
8. **Teste a funcionalidade:**
   - Digite um salário (ex: 1000)
   - Escolha um percentual (40%, 45% ou 50%)
   - Clique em "Calcular Novo Salário"
   - Verifique o resultado no diálogo

---

## ✅ Resultado Final

O aplicativo apresentará:

✅ Campo para entrada de salário  
✅ Três opções de percentual de aumento  
✅ Botão para calcular  
✅ AlertDialog com novo salário em R$  
✅ Cálculo correto de aumentos  
✅ Interface simples e responsiva  

---

## 🎓 Tabela de Referência Rápida

### Percentuais Pré-configurados

```
40% = 0.4   (Aumento de 40%)
45% = 0.45  (Aumento de 45%)
50% = 0.5   (Aumento de 50%)
```

### Fórmulas Rápidas

```
Novo = Atual + (Atual × 0.40)  [40%]
Novo = Atual + (Atual × 0.45)  [45%]
Novo = Atual + (Atual × 0.50)  [50%]
```

### Exemplos Rápidos

| Salário | 40% | 45% | 50% |
|---------|-----|-----|-----|
| R$ 1.000 | R$ 1.400 | R$ 1.450 | R$ 1.500 |
| R$ 2.000 | R$ 2.800 | R$ 2.900 | R$ 3.000 |
| R$ 3.000 | R$ 4.200 | R$ 4.350 | R$ 4.500 |

---

## 🔧 Possíveis Melhorias

- 🎨 Adicionar mais opções de percentual
- 💾 Salvar histórico de cálculos
- 📊 Mostrar gráfico de comparação
- 🔔 Adicionar validação de entrada
- 💰 Suportar diferentes moedas
- 📱 Melhorar design com Material Design
- ⚙️ Permitir valores customizados de percentual
- 📈 Calcular impostos sobre o aumento

---

## ⚠️ Possíveis Erros e Soluções

### Erro: "NumberFormatException"
- **Causa:** Campo EditText vazio ou com texto inválido
- **Solução:** Adicionar validação antes de converter

```java
if (edsalario.getText().toString().isEmpty()) {
    Toast.makeText(this, "Digite um salário válido", Toast.LENGTH_SHORT).show();
    return;
}
```

### Erro: "NullPointerException no getCheckedRadioButtonId()"
- **Causa:** Nenhum RadioButton foi selecionado
- **Solução:** Definir um RadioButton como padrão (`android:checked="true"`)

### Erro: "Nenhuma opção foi selecionada"
- **Causa:** RadioGroup vazio
- **Solução:** Verificar se todos os RadioButton estão dentro do RadioGroup

---

## 👨‍💻 Autor

Desenvolvido como atividade de aprendizado em Android com Java.

---

## 📝 Licença

Este projeto é fornecido como material educacional.

---

## 🤝 Contribuições

Sugestões e melhorias são bem-vindas!

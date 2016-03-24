### Zu implementierende Methoden

```java
void renderPossibleAnswer(int position, String possibleAnswerText);
```
Über diese Methode sollen Sie den Text eines RadioButtons aktualisieren.
Der erste Parameter `position` gibt an, welcher `RadioButton` innerhalb der `RadioGroup` aktualisiert werden soll.
Wenn also position == 0 ist, dann soll der Text `possibleAnswerText` für den ersten RadioButton gesetzt werden.
Nutzen Sie folgende Funktion der Klasse `RadioGroup`:

`View getChildAt(int index)`

Beispiel:

`RadioButton radioButton = (RadioButton) radioGroup.getChildAt(index);`

```java
void clearCheckedRadioButton();
```
Über diese Methode soll der aktuell markierte RadioButton zurückgesetzt werden (soll also nicht mehr markiert sein).
```java
void renderQuestion(String questionText);
```
In dieser Methode soll der Text der TextView mit der neuen Frage (questionText) aktualisiert werden.
```java
void renderActionBarSubtitle(String subtitleText);
```
In dieser Methode soll der Untertitel der ActionBar aktualisiert werden. Nutzen Sie die Methode `getSupportActionBar()` um auf die ActionBar zuzugreifen.
```java
void checkPossibleAnswer(final int radioButtonId);
```
Über diese Methode soll der RadioButton mit der Id `radioButtonId` markiert werden.
```java
void setAnswerButtonEnabled();
```
In dieser Methode soll der Button aktiviert werden.
```java
void setAnswerButtonDisabled();
```
In dieser Methode soll der Button deaktiviert werden.
```java
void onQuizEnd(int correctAnswers, int wrongAnswers);
```
Diese Methode wird aufgerufen, wenn die letzte Frage des Quiz beantwortet wurde.
```java
int getIndexOfRadioButtonInRadioGroupFor(int radioButtonId);
```
In dieser Funktion sollen Sie die Position des RadioButtons mit der Id `radioButtonId` innerhalb der RadioGroup zurückliefern.

Nutzen Sie folgendes Beispiel:        
```java
View radioButton = radioGroup.findViewById(radioButtonId);
int positionOfRadioButtonInRadioGroup = radioGroup.indexOfChild(radioButton);
```
### Interface Quiz

Zugriff auf das Quiz in der MainActivity:
```java
getQuiz()
```
Methode | Beschreibung
------- | ------------
`getQuiz().submitAnswer()` | Nutzen Sie diese Methode um die aktuelle Frage zu beantworten
`getQuiz().setCheckedRadioButtonId(int radioButtonId)` | Nutzen Sie diese Methode um in der Applikationslogik den aktuell markierten `RadioButton` zu setzen. Dieser Aufruf ist bereits im folgenden Beispiel bereits enthalten.

### Beispiel MainActivity

```java
public class MainActivity extends QuizActivity {

    /*
     * Hier Felder anlegen für die Views aus dem Layout
     */
    private RadioGroup radioGroup;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        //Hier die erzeugten Views referenzieren über "findViewById(...) und gegebenenfalls Listener setzen"
        radioGroup = (RadioGroup) findViewById(R.id.radioGroup);
        radioGroup.setOnCheckedChangeListener(new RadioGroup.OnCheckedChangeListener() {
            @Override
            public void onCheckedChanged(RadioGroup group, int checkedId) {
                getQuiz().setCheckedRadioButtonId(checkedId);
            }
        });    
    }

    @Override
    public void renderPossibleAnswer(int index, String possibleAnswerText) {

    }

    @Override
    public void clearCheckedRadioButton() {

    }

    @Override
    public void renderQuestion(String questionText) {

    }

    @Override
    public void renderActionBarSubtitle(String subtitleText) {

    }

    @Override
    public void checkPossibleAnswer(int radioButtonId) {

    }

    @Override
    public void setAnswerButtonEnabled() {

    }

    @Override
    public void setAnswerButtonDisabled() {

    }

    @Override
    public void onQuizEnd(final int correctAnswers, final int wrongAnswers) {

    }

    @Override
    public int getIndexOfRadioButtonInRadioGroupFor(final int radioButtonId) {
        View radioButton = radioGroup.findViewById(radioButtonId);
        int positionOfRadioButtonInRadioGroup = radioGroup.indexOfChild(radioButton);
        return positionOfRadioButtonInRadioGroup;
    }
```
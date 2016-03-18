## Zu implementierende Methoden

```java
void renderPossibleAnswer(int index, String possibleAnswerText);
```
Über diese Methode sollen Sie den Text eines RadioButtons aktualisieren.
Der erste Parameter `index` gibt an, an welcher `RadioButton` innerhalb der `RadioGroup` aktualisiert werden soll.
Nutzen Sie folgende Funktion der Klasse `RadioGroup`:
`View getChildAt(int index)`
Beispiel:
RadioButton radioButton = (RadioButton) answersRadioGroup.getChildAt(index);

```java
void clearCheckedRadioButton();
```
Über diese Methode soll der aktuell markierte RadioButton zurückgesetzt werden (soll also nicht mehr markiert sein).
```java
void renderQuestion(String questionText);
```
In dieser Methode soll der Text der TextView mit der neuen Frage (questionText) aktualisiert werden.
```java
void renderActionBarSubtitle(String text);
```
In dieser Methode soll der Untertitel der ActionBar aktualisiert werden. Nutzen Sie die Methode `getSupportActionBar()` um auf die ActionBar zuzugreifen.
```java
void checkPossibleAnswer(final int radioButtonId);
```
Über diese Methode soll der RadioButton mit der Id `radioButtonId` markiert werden.
```java
void setAnswerButtonEnabledOrDisabled(boolean enabled);
```
In dieser Methode soll der Button aktiviert oder deaktiviert werden.
```java
void onQuizEnd(final int correctAnswers, final int wrongAnswers);
```
Diese Methode wird aufgerufen, wenn die letzte Frage des Quiz beantwortet wurde.
```java
int getIndexOfRadioButtonInRadioGroupFor(final int radioButtonId);
```
In dieser Funktion sollen Sie die Position des RadioButtons mit der Id `radioButtonId` innerhalb der RadioGroup zurückliefern.

Nutzen Sie folgendes Beispiel:        
```java
View radioButton = radioGroup.findViewById(radioButtonId);
int positionOfRadioButtonInRadioGroup = radioGroup.indexOfChild(radioButton);
```
### Javadoc

<a target="blank_" href="http://aschattney.github.io/quizlib-javadoc/">Link</a>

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
        Toolbar toolbar = (Toolbar) findViewById(R.id.toolbar);
        setSupportActionBar(toolbar);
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
}
```
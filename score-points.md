in (ScoreManager.cs)
// whenever we are dragging in enemy health, player health, movement in an object we are creating an instance of that class and applying it to the game object.
// so they are all instances of the class and all the variables are instance variable.They are like each enemy, player has its own behaviour.
// and the static variable is not an instance they belong to the class itself, i.e. we don't need any instance to tell the static function what to do. 
public Static int score;

Text text;

void Awake ()
{
  text = GetComponent<Text>();
  score = 0;
}

void update ()
{
  text.text = "Score:" + score;         
// we are changing the text property of the text component.
}

in (EnemyHealth.cs)
public void StartSinking ()
{
  ScoreManager.score += scoreValue;
}

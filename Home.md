# 1. Car
## set car

Add wheels on a car and tag all wheels as "wheel", which would be used at parking.<br>
Add **CarEntity**, **Rigidbody2D**, **Polygon Collider2D** on the car.

## Basic Control
The code below shows how players could control the car by using keyboard.
```C#
// Update is called once per frame
void FixedUpdate(){
    if(Input.GetKey(KeyCode.UpArrow)){
        // Speed up
        m_Velocity = Mathf.Min(maxVelocity, m_Velocity + Time.fixedDeltaTime * acceleration);
    }
    if(Input.GetKey(KeyCode.DownArrow)){
        if(m_Velocity > 0){  // Brake
            m_Velocity = m_Velocity - Time.fixedDeltaTime * deceleration;
        }else{  // Backward
            m_Velocity = Mathf.Max(maxVelocityBackward, m_Velocity - Time.fixedDeltaTime * deceleration * 0.5f);
        }
    }
        
    m_DeltaMovement = m_Velocity * Time.fixedDeltaTime;

    if(Input.GetKey(KeyCode.LeftArrow)){
        // Turn left
        m_FrontWheelAngle = Mathf.Clamp(
            m_FrontWheelAngle + Time.fixedDeltaTime * turnAngularVelocity,
            - WHEEL_ANGLE_LIMIT,  // minimum
            WHEEL_ANGLE_LIMIT  // Maximum
        );
        UpdateWheels();
    }
    if(Input.GetKey(KeyCode.RightArrow)){
        // Turn right
        m_FrontWheelAngle = Mathf.Clamp(
            m_FrontWheelAngle - Time.fixedDeltaTime * turnAngularVelocity,
            - WHEEL_ANGLE_LIMIT,  // minimum
            WHEEL_ANGLE_LIMIT  // Maximum
        );
        UpdateWheels();
    }
}
```

## Smooth turning 
To make the control of car more smoothly and feel more real, we add the code below.<br>
The wheels would automatically turn back to the center without pressing right or left arrow key.

```C#
// 沒有按左右的時候，車慢慢回正
if(!(Input.GetKey(KeyCode.RightArrow) | Input.GetKey(KeyCode.LeftArrow))) {
    if(Mathf.Abs(m_FrontWheelAngle) < 0.05){
        m_FrontWheelAngle = 0;
    }
            
    if(m_FrontWheelAngle > 0){  // turning left
        m_FrontWheelAngle -= Time.fixedDeltaTime * turnAngularVelocity * 1.5f;
    }else if(m_FrontWheelAngle < 0){  // turning right
        m_FrontWheelAngle += Time.fixedDeltaTime * turnAngularVelocity * 1.5f;
    }
}
UpdateWheels();
```

# 2. Obstacle
We want to make an obstacle, which means a car would stop by hitting it.<br>
Additionally, to make the hit visualize, the car and the obstacle would turn red.
## road-block
Add an image of road-block, and add **ObstacleEntity** and **Box Collider2D** on it.

## ObstacleEntity
The code below would make the obstacle red when hit.
```C#
void OnCollisionEnter2D(Collision2D collision){
    m_TargetRenderer.color = Color.red;
}
void OnCollisionExit2D(Collision2D collision){
    m_TargetRenderer.color = Color.white;
}
```

## CarEntity
Since we make several cars with different color by Sprite Renderer, we have to record the initial color.<br>
Therefore we can turn the color back when the car exits collider.

```C#
// Color
Color initialColor;
SpriteRenderer m_TargetRenderer;
void Start() {
    m_TargetRenderer = this.GetComponent<SpriteRenderer>();
    initialColor = m_TargetRenderer.color;
}

// Change color when colliding
[SerializeField] SpriteRenderer[] m_Renderers = new SpriteRenderer[5];
void ResetColor(){
    ChangeColor(initialColor);
}
```

# 3. Parking space
Players have to park their car right inside the parking space. <br>
The car could only enter from the yellow line.<br>
White lines are obstacles.<br>
When the car parks successfully, the parking space turns green.

 ## Set parking space
Add **Edge Collider2D** on white lines, and add **Box Collider2D** on yellow line and the parking space.<br>
Add **Children** script on the parking space.

## Children
We count the times that wheels enter the box collider.
```C#
public int collisionCount = 0;
bool isColliding = false;

void Start() {
    myChildren = GetComponentsInChildren<SpriteRenderer>();
}

void Update() {
    if(!isColliding) {
        if (collisionCount >= 4) {  
            ChangeColor(Color.green);
        }else {
            ResetColor();
        }
    }
}

void OnTriggerEnter2D(Collider2D coll) {
    if (coll.tag == "wheel") {
        collisionCount++;
      }
}
void OnTriggerExit2D(Collider2D coll) {
    if (coll.tag == "wheel") {
        collisionCount--;
    }
}
```

# 4. Mushroom
We  want add a hilarious item, which would make the car unable to drive into the parking space.<br>
Add a mushroom with **Mushroom**(script) and **Polygon Collider2D**.

## become bigger
Since we want the car having the same effect as Mario eating the mushroom, we add the below code in CarEntity.
```C#
IEnumerator biggerSize() {
    float temp_Velocity = this.m_Velocity;
    Stop();
    yield return new WaitForSeconds(0.2f);
    this.transform.localScale += new Vector3(0.1f, 0.5f, 0f);
    yield return new WaitForSeconds(0.2f);
    this.transform.localScale += new Vector3(0.1f, 0.5f, 0f);
    yield return new WaitForSeconds(0.2f);
    this.transform.localScale += new Vector3(0.1f, 0.5f, 0f);
    this.m_Velocity = temp_Velocity;
}
```

## Trigger mushroom
Call the function above.
```C#
void OnTriggerEnter2D(Collider2D other){
    // Trigger mushroom
    Mushroom mushroom = other.gameObject.GetComponent <Mushroom>();
    if(mushroom != null){
        ChangeColor(Color.green);
        StartCoroutine(biggerSize());
        this.Invoke("ResetColor", 0.1f);
    }
}
```

# 5. Tracing Camera
We want the camera to trace the car so that the car would not move outside the window.<br>
The code below shows how we do it.

## TracingCameraEntity
```C#
public class TracingCameraEntity : MonoBehaviour {
    
    public GameObject targetObject;
    public float MOVING_THERSHOLD = 3f;

    void Update() {
        Vector3 deltaPos = targetObject.transform.position - this.transform.position;
        Vector3 position = deltaPos * Time.deltaTime;

        this.transform.position += new Vector3(position.x, position.y, 0);
    }

    void LateUpdate() {
        Vector2 deltaPos = this.transform.position - targetObject.transform.position;
        if(deltaPos.magnitude > MOVING_THERSHOLD){
            deltaPos.Normalize();

            Vector2 newPosition = new Vector2(targetObject.transform.position.x, targetObject.transform.position.y) + deltaPos * MOVING_THERSHOLD;
            this.transform.position = new Vector3(newPosition.x, newPosition.y, this.transform.position.z);
        }
    }
}
```

# 6. Three-Car Controller
We create 3 cars with different colors for player to select.<br>
To trace different cars, we create 3 cameras for each car.<br>
In order to switch between different cameras when selecting cars, we create a game object called "Control Center" and add the following code to it.

## Control Center
```C#
void Start() {
    Select(m_SelectedIndex);
}

void Update() {
    if(Input.GetKeyDown(KeyCode.C)) {
        Next();
    }
}

void Next() {
    m_SelectedIndex++;
    if(m_SelectedIndex >= m_Cameras.Length) {
        m_SelectedIndex = 0;
    }
    Select(m_SelectedIndex);
}
void Select(int index) {
    for(int i = 0; i < m_Cameras.Length; i++) {
        m_Cameras[i].enabled = i == index;
        m_Cars[i].enabled = i == index;
    }
}
```

# 7. Ending Scene
The ultimate goal for this game is to park 2 cars into the 2 parking spaces (parallel parking and reverse parking).<br>
If this goal is achieved, the scene is designed to be fulled with flourishing mushrooms meaning that the player has successfully passed the game.<br>
First, we set the mushroom object as a prefab. Then we add the following code to get the "mushroom-flourishing-effect".

```C#
IEnumerator mushrooming() {
    yield return new WaitForSeconds(2f);
    for(int i = 0; i < m_Cars.Length; i++) {
        GameObject.Destroy(m_Cars[i].gameObject);
    }
    
    float x;
    float y;
    float z;

    while(mush_num < 100) {
        x = Random.Range(-18, 18);
        y = Random.Range(-10, 10);
        z = 0f;
        
        var prefab = Resources.Load<GameObject>("prefabs/mushroom");
        GameObject.Instantiate(prefab, new Vector3(x, y, z), Quaternion.identity);
        yield return new WaitForSeconds(0.2f);
        mush_num++;
    }
    Debug.Log("Done!!!");
    Application.Quit();
}
```


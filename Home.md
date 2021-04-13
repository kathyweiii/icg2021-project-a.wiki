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
```

## Smooth turning 
To make the control of car more smoothly and feel more real, we add the code below.

```C#
        // 沒有按左右的時候，車慢慢回正
        if(!(Input.GetKey(KeyCode.RightArrow) | Input.GetKey(KeyCode.LeftArrow))){
            if(Mathf.Abs(m_FrontWheelAngle) < 0.05){
                m_FrontWheelAngle = 0;
            }
            
            if(m_FrontWheelAngle > 0){  // turning left
                m_FrontWheelAngle -= Time.fixedDeltaTime * turnAngularVelocity * 1.5f;
            }else if(m_FrontWheelAngle < 0){  // turning right
                m_FrontWheelAngle += Time.fixedDeltaTime * turnAngularVelocity * 1.5f;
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
        // ChangeColor(Color.white);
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
We  want add a hilarious  item, which would make the car unable to drive into the parking space.<br>
Add a mushroom with **Mushroom**(script) and **Polygon Collider2D**.

## become bigger
Since we want the car having the same effect as Mario eating the mushroom, we add the below code in CarEntity.
```C#
IEnumerator biggerSize() {
        float temp_Velocity = this.m_Velocity;
        Stop();
        yield return new WaitForSeconds(0.2f);
        this.transform.localScale += new Vector3(0.1f, 0.5f, 0f);
        // yield return new WaitForSeconds(0.1f);
        // this.transform.localScale -= new Vector3(0.1f, 0.1f, 0f);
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
```





<h1>1. Car</h1>
<h2>1.1 set car</h2>
Add wheels on a car and tag all wheels as "wheel", which would be used at parking.  
Add CarEntity, Rigidbody2D, Polygon Collider2D on the car.

<h2>1.2 CarEntity </h2>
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


<h1>2.road-block</h1>

 

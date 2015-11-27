### OnLaunchpadKeyPressed
Simple event which is called when you press a key on the launchpad.   

**How to use:**  
`Interface lint = new Interface();`   
`lint.OnLaunchpadKeyPressed += new LaunchpadKeyEventHandler(testKeyEvent);`   
    
`void testKeyEvent(object sender, LaunchpadKeyEventArgs e)`   
`{`   
`  //Code here (EventArgs e contain GetX() and GetY() to get the pressed LED)`   
`}`   

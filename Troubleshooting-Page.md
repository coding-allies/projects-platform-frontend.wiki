## Q & A
If you see "Something is already running on port 3000"? (on Macs)   
`lsof -i tcp:3000 `  
`sudo kill your_PID_num`
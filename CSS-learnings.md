1)_**Arrow box in css**_:
     question was to make a box with arrow
     use following css
    <pre>
     .arrow{  
        width: 0;   
        height: 0; 
        border-left: 50px solid transparent;  
        border-right: 50px solid transparent;  
        border-top: 50px solid transparent;  
        border-bottom: 50px solid black;  
     }  
    </pre>

2)**_Box shadow control in Angular Material_**:
Use class in conjunction with md-elevation-z0 class to create custom borders on 
card components of Angular Material.
<pre> 
.bottom-shadow{
    box-shadow: inset 0px -1px 0px 0px rgba(0, 0, 0, 0.2),
    0px 0px 0px 0px rgba(0, 0, 0, 0.14),
    0px 0px 0px 0px rgba(0, 0, 0, 0.12)
} 
</pre>

Example
`<mat-expansion-panel class="mat-elevation-z0 bottom-shadow" >`
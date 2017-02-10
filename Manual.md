The first screen of the application is shown in the following figure. 

![imagem 1](https://uploaddeimagens.com.br/images/000/833/191/full/print1.PNG?1486760657)

It has 2 main components: (i) a frame with several options (left side) and (ii) a map (right side). 
In the frame, the user is able to select the layer to be visualized in the screen, draw an input geometry object to be inferred by FIFUS, and set the fuzzy inference method option as well as the defuzzification method to be used in the inference process. 

Note that the layers are the Fuzzy Spatial Antecedents (FSAs) and thus, are composed by fuzzy spatial objects. Further, they are overlapped, which represents transition zones. However, the user can select which layer he/she wants to see (in the previous figure the Texture was selected). 

In the next figure, we click at the Organic Matter button in order to also visualize the fuzzy regions of the Organic Matter layer (in green). Note that they overlay with the fuzzy regions of the Texture layer (in red) since we are visualizing both of them.

![imagem 2](https://uploaddeimagens.com.br/images/000/833/194/full/print2.PNG?1486760738)

In the next figure, we click at the Drainage button with the objective to show the fuzzy regions of the Drainage layer (in blue). As a final result, we are visualizing all the layers (i.e., FSAs) of our application. However, the visualization can be a little bit confuse. Therefore, we are able to hide the visualization of any layer by simply clicking on them. In the next figures of this manual, we will hide the visualization of the Texture layer and the Organic Matter layer in the next figures.

![imagem 3](https://uploaddeimagens.com.br/images/000/833/200/full/print3.PNG?1486760933)

Until now, we know how to visualize all the layers of our application. Now, let's perform our first inference process by drawing a simple point. We can do this by clicking at the Point button in the Draw a Geometry area. The next step, is to click in any location inside of the fuzzy regions showed in the screen.

As a result, we will have a point in the map with an labeled inferred value that indicates the recommendation level to cultivate soybean at this point. This inferred value was obtained by using the FIFUS algorithm, that employed the Mamdani's inference and the centroid defuzzification method. Note that the Message History area (left side) is now updated with the information about this inferred point, which has 46.07% of the recommendation.

![imagem 4](https://uploaddeimagens.com.br/images/000/833/210/full/print5.PNG?1486761255)





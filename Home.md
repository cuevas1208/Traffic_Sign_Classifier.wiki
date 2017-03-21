<body>
  <h1>Using deep learning to read street signs</h1>

  <div class="entry">
<p></p>

<p style="text-align:center; font-size:75%; font-style: italic;">Examples of images, taken from the Kaggle and the Chars74k website</p>

<p>This is a <a href="http://arxiv.org/abs/1409.1556">VGG</a> style convolution neural network with heavy data augmentation. It gets 83.3% on a holdout validation dataset of 6,220 images and <a href="https://www.kaggle.com/c/street-view-getting-started-with-julia/leaderboard">first place</a> on the Kaggle leaderboards.</p>

<h2 id="image-pre-processing">Image pre-processing</h2>

<p>
Prepocessing the data will help the neural network to produce accurate forecasts.In other to get better results with predicting external images, pre-processing and augmentation techniques were used to rescale, change image view angle, and brightness. Data set for was previewlee resized to 32x32, and thought the pre-processing processes it was stretch by a factor or 1.3. 
</p>

<p>
Knowing that traffic signs can dramatically change brightness dues to times of the day, or weather, jittered was used to randomizing brightness tones. 
</p>

<h2 id="architecture">Architecture</h2>
<p>
INPUT => CONV => ELU => POOL => CONV => ELU CONV => ELU => POOL => FC => ELU => FC
</p>
<p>I am using 3 convolution layers with filter size 7x7, 3x3, and 4x4. ELU activations, after every convolution layer and Max pooling layer. After the convolution layers I am using 2 hidden layers with dropout and a 43 output. 
</p>

<table>
  <thead>
    <tr>
      <th style="text-align: center"><strong>Layer Type</strong></th>
      <th style="text-align: center"><strong>Channels</strong></th>
      <th style="text-align: center"><strong>Size</strong></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="text-align: center">Input</td>
      <td style="text-align: center">1</td>
      <td style="text-align: center">32x32</td>
    </tr>
    <tr>
      <td style="text-align: center">Convolution</td>
      <td style="text-align: center">16</td>
      <td style="text-align: center">7x7</td>
    </tr>
    <tr>
      <td style="text-align: center">Max pool</td>
      <td style="text-align: center">32</td>
      <td style="text-align: center">2x2</td>
    </tr>
    <tr>
      <td style="text-align: center">Convolution</td>
      <td style="text-align: center">32</td>
      <td style="text-align: center">3x3</td>
    </tr>
    <tr>
      <td style="text-align: center">Convolution</td>
      <td style="text-align: center">64</td>
      <td style="text-align: center">4x4</td>
    </tr>
    <tr>
      <td style="text-align: center">Max pool</td>
      <td style="text-align: center">128</td>
      <td style="text-align: center">2x2</td>
    </tr>
    <tr>
      <td style="text-align: center">Fully connected</td>
      <td style="text-align: center">1024 to 688</td>
      <td style="text-align: center">-</td>
    </tr>
    <tr>
      <td style="text-align: center">Dropout</td>
      <td style="text-align: center">-</td>
      <td style="text-align: center">0.4</td>
    </tr>
    <tr>
      <td style="text-align: center">Fully connected</td>
      <td style="text-align: center">688 to 172</td>
      <td style="text-align: center">-</td>
    </tr>
    <tr>
      <td style="text-align: center">Dropout</td>
      <td style="text-align: center">-</td>
      <td style="text-align: center">0.4</td>
    </tr>
    <tr>
      <td style="text-align: center">Fully connected</td>
      <td style="text-align: center">172 to 43</td>
      <td style="text-align: center">-</td>
    </tr>
  </tbody>
</table>

<h2 id="training-algorithm">Training Algorithm</h2>

<p>The network was trained with stochastic gradient descent (SGD) and Nesterov momentum fixed at 0.9. Training was done in 300 iterations with an initial learning rate of 0.03, after 225 epochs the learning rate was dropped to 0.003 and then dropped again to 0.0003 after 275 epochs. This allowed the network to fine-tune itself with smaller updates once the classification accuracy got very high.</p>

<p class="center"><img src="http://i.imgur.com/bOayn0t.jpg" alt="training_plot" /></p>

<p style="text-align:center; font-size:75%; font-style: italic;">Training plot showing categorical cross entropy and percent correct on validation set</p>

<h2 id="data-augmentation">Data augmentation</h2>

<p>Data augmentation is done to artificially increase the size of the dataset. Various affine transformations are applied to slightly perturb each image so that the network will receive a different variation of each image on every iteration.</p>

<ul>
  <li>Random rotations between -10 and 10 degrees.</li>
  <li>Random translation between -10 and 10 pixels in any direction.</li>
  <li>Random zoom between factors of 1 and 1.3.</li>
  <li>Random shearing between -25 and 25 degrees.</li>
  <li>Bool choice to invert colors.</li>
  <li>Sobel edge detector applied to 1/4 of images.</li>
</ul>

<p class="center"><img src="http://i.imgur.com/vNkJrKi.png =128x" alt="Original" /><img src="http://i.imgur.com/0G8Khxv.gif =128x" alt="Augmented" /></p>

<p style="text-align:center; font-size:75%; font-style: italic;">On the left is the original image, on the right are possible variations that the network can receive as input.</p>

<h3 id="references">References</h3>

<ul>
  <li>Karen Simonyan, Andrew Zisserman, “Very Deep Convolutional Networks for Large-Scale Image Recognition”, <a href="http://arxiv.org/abs/1409.1556">link</a></li>
  <li>Ren Wu, Shengen Yan, Hi Shan, Qingqing Dang, Gang Sun, “Deep Image: Scaling up Image Recognition”, <a href="http://arxiv.org/vc/arxiv/papers/1501/1501.02876v1.pdf">link</a></li>
  <li>Alex Krizhevsky, Ilya Sutskever, Geoffrey E. Hinton, “ImageNet Classification with Deep Convolutional Neural Networks”, <a href="http://papers.nips.cc/paper/4824-imagenet-classification-with-deep-convolutional-neural-networks">link</a></li>
  <li>Sander Dieleman, “Classifying plankton with deep neural networks”, <a href="http://benanne.github.io/2015/03/17/plankton.html">link</a></li>
  <li>Kaiming He, “Delving Deep into Rectifiers: Surpassing Human-Level Performance on ImageNet Classification”, <a href="http://arxiv.org/pdf/1502.01852v1.pdf">link</a></li>
  <li>Xavier Glorot, Yoshua Bengio, “Understanding the difficulty of training deep feedforward neural networks”, <a href="http://jmlr.org/proceedings/papers/v9/glorot10a/glorot10a.pdf">link</a></li>
</ul>

  </div>

  <div class="date">
    Written on Dec 20, 2016
  </div>
  </body>
</html>

**Welcome** to `the markdown` wiki!
[mon profil](dev-ghislain.uaclab.net)

```html
<?php
  $index=true;
  session_start();
?>

<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>page d'acceuil</title>
    
    <link rel="stylesheet" href="bootstrap/bootstrap-5.3.3-dist/css/bootstrap.css">
    <link rel="stylesheet" href="bootstrap-icons/bootstrap-icons.css">
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header class="m-3 ">
      <?php 
        include_once("nav.php");
      ?>
    </header>
    
    <main class="m-3 ">
      <?php
        if(isset($_GET['err'])){
          echo $fonct['fonction'];
        }
      ?>
      
    
        <section class="carousel m-3">
          <div class="col-md-7 p-2  ">
            <div id="carouselExampleInterval justify-content-center" class="carousel slide" data-bs-ride="carousel">
                <div class="carousel-inner">
                <div class="carousel-item active" data-bs-interval="3000">
                    <img src="image/pexels1.jpg" class="d-block w-100"  alt="...">
                </div>
                <div class="carousel-item" data-bs-interval="3000">
                    <img src="image/navcopie.jpg" class="d-block w-100" alt="...">
                </div>
                <div class="carousel-item">
                    <img src="image/app1.jpg" class="d-block w-100" alt="...">
                </div>
                </div>
                <button class="carousel-control-prev" type="button" data-bs-target="#carouselExampleInterval" data-bs-slide="prev">
                <span class="carousel-control-prev-icon" aria-hidden="true"></span>
                <span class="visually-hidden">Previous</span>
                </button>
                <button class="carousel-control-next" type="button" data-bs-target="#carouselExampleInterval" data-bs-slide="next">
                <span class="carousel-control-next-icon" aria-hidden="true"></span>
                <span class="visually-hidden">Next</span>
                </button>
            </div>
          </div>
        </section>
        <section class="m-3">
            <div class="bg bg-secondary p-5  text text-center">
                <h1>UNIVERSITE DE L’ASSOMPTION AU CONGO</h1>
            </div>
        </section>
        <section class="m-3">
            <p>Lorem ipsum dolor, sit amet consectetur adipisicing elit. Ipsam officia pariatur ullam animi enim nulla at vero quod repudiandae blanditiis nihil dolore iusto libero deleniti, sed dicta non inventore. Ab natus, quibusdam hic quod vero obcaecati optio beatae recusandae tenetur facere inventore fugit eaque? Pariatur necessitatibus voluptatem odio consectetur, ad sed aperiam labore excepturi porro id, earum aut praesentium maiores ducimus eaque. Optio quis praesentium officia sed tempora, quos delectus deleniti atque possimus minima, eveniet ad distinctio exercitationem ipsa voluptatum laudantium repellat? Consectetur quo veritatis quis aliquam rem provident, illo ratione, eaque, ea temporibus quisquam. Magnam reiciendis accusamus perferendis. Nesciunt aperiam error sint, ipsum culpa blanditiis voluptas sed quia debitis commodi sit quaerat ipsa! Veniam recusandae ullam excepturi expedita obcaecati!</p>
            <div>
          <div class="bd-example m-3">
          <div class="accordion" id="accordionExample">
            <div class="accordion-item">
              <h4 class="accordion-header" id="headingOne">
                <button class="accordion-button" type="button" data-bs-toggle="collapse" data-bs-target="#collapseOne" aria-expanded="true" aria-controls="collapseOne">
                  Faculté d'Informatique de Gestion 
                </button>
              </h4>
              <div id="collapseOne" class="accordion-collapse collapse show" aria-labelledby="headingOne" data-bs-parent="#accordionExample">
                <div class="accordion-body">
                  <p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Rerum facilis numquam tenetur, illo voluptatibus enim animi quam sequi! Aliquam, omnis. Facilis aut maxime architecto nostrum. Recusandae enim voluptas at! Aperiam nisi assumenda quis vitae consequuntur cupiditate unde facilis vero, aliquam laudantium dolore facere, consectetur earum similique, perspiciatis labore accusantium porro nulla. Aliquid nisi eos magnam quaerat repellendus, rerum dolorum! Distinctio natus saepe nihil odio adipisci voluptatem laboriosam voluptate velit consequuntur.</p>
                </div>
              </div>
            </div>
            <div class="accordion-item">
              <h4 class="accordion-header" id="headingTwo">
                <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#collapseTwo" aria-expanded="false" aria-controls="collapseTwo">
                  Faculté de Polytechnique
                </button>
              </h4>
              <div id="collapseTwo" class="accordion-collapse collapse" aria-labelledby="headingTwo" data-bs-parent="#accordionExample">
                <div class="accordion-body">
                  <p>Lorem ipsum dolor sit amet consectetur, adipisicing elit. Temporibus sit facere iste ullam nemo ex, aut ratione harum aperiam soluta facilis nulla, asperiores cupiditate dolorum voluptates quae ipsum exercitationem. Qui deleniti quo voluptatem mollitia autem nesciunt neque fuga sequi modi fugit obcaecati, tempore in iusto laborum, officia a officiis distinctio veniam atque ipsa. Quisquam corporis nam eos voluptatibus dolore nihil, magnam temporibus distinctio, consequuntur neque debitis ex laboriosam atque doloribus?</p> 
                </div>
              </div>
            </div>
            <div class="accordion-item">
              <h4 class="accordion-header" id="headingThree">
                <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#collapseThree" aria-expanded="false" aria-controls="collapseThree">
                  Faculté des lettres et sciences humaines
                </button>
              </h4>
              <div id="collapseThree" class="accordion-collapse collapse" aria-labelledby="headingThree" data-bs-parent="#accordionExample">
                <div class="accordion-body">
                  <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Quaerat ratione iusto, soluta quidem autem modi ipsa facere exercitationem deserunt, dolor molestias cumque corporis, quisquam magni tempora quam odio fugiat a numquam aliquid labore dicta! Distinctio doloribus cum sunt facere saepe quasi vero porro debitis, corrupti exercitationem necessitatibus quibusdam tempore ex omnis voluptatibus ut obcaecati voluptate nemo ratione deleniti, cumque magnam? Non itaque repellat voluptatem voluptatibus pariatur aut delectus necessitatibus ducimus.</p>
                </div>
              </div>
            </div>
          </div>
          </div>
        </div>
        </section>
    </main>
    <footer>
        <?php
           
             require_once("footer.php");
        ?>
    </footer>
    <script src="bootstrap/bootstrap-5.3.3-dist/js/bootstrap.bundle.js"></script>
</body>
</html>
```

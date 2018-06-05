 $('#subirAveria').click(function(){
      
         if($("#imagenAveria").val()!=""){
      
      
      //información del formulario
      var formData = new FormData($(".formulario")[0]);
      var message = ""; 
      //hacemos la petición ajax  
      $.ajax({
         url: 'fileUploadAveria.php',  
         type: 'POST',
      // Form data
      //datos del formulario
      data: formData,
      //necesario para subir archivos via ajax
      cache: false,
      contentType: false,
      processData: false,
      //mientras enviamos el archivo
      beforeSend: function(){
      },
      //una vez finalizado correctamente
      success: function(data){
         console.log("archivo cargado");
         $('#fileLead')[0].reset();
         loadFile();
      
      },
      //si ha ocurrido un error
      error: function(){
      }
      });
      
      }else{
      
      swal({
         title: "Importante",
         text: "No se han selecionado ninguna imagen",
         type: "warning",
         confirmButtonClass: "btn-warning"
      });
      
      }
      
      });
      
      

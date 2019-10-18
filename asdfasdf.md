    function addToCart(req, res, next) {
      products.get(req.params.id)
        .then(result => {
          if (!result) {
            next();
            return;
          }
          let update = {
            $push: {
              wagon: {
                product: req.params.id,
                quantity: req.body.quantity,
                productData: result.toJSON(),
              },
            },
          };
          User.update(req.user._id, update)
            .then(user => {
              return user.populateWagon();
            })
            .then(saved => {
              res.send(saved.wagon).status(200);
            });
        })
        .catch(next);
    }
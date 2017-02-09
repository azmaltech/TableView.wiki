Table View 1
//  Copyright © 2016 Mohammad Azmal Hossain. All rights reserved.


import UIKit


class ViewController: UIViewController,UITableViewDataSource,UITableViewDelegate{
  
var animal = ["cat","Tiger","Cow","Lion","Bear"]
  
  func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
    return animal.count
  }
  
  func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
    let cell = UITableViewCell()
    let animalCell = animal[indexPath.row]
   cell.textLabel?.text = animalCell
    return cell
  }
  
  
override func viewDidLoad() {
    super.viewDidLoad()
 
    }
  
  override func didReceiveMemoryWarning() {
    super.didReceiveMemoryWarning()
    
  }
  
}



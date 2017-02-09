// Table View 0
import UIKit

class ViewController: UIViewController,UITableViewDataSource,UITableViewDelegate{

  func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
    return 10
  }
  
  func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
    let cell = UITableViewCell()

    // cell.textLabel?.text = "hello world"
    cell.textLabel?.text = "hello world \(indexPath.row)"
    return cell
  }
  
  
override func viewDidLoad() {
    super.viewDidLoad()
 
    }
  
  override func didReceiveMemoryWarning() {
    super.didReceiveMemoryWarning()
    
  }
  
}


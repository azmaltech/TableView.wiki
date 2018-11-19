

import UIKit

class ViewController: UIViewController,UITableViewDelegate, UITableViewDataSource {
  
  
  var tableView: UITableView  =   UITableView()
  
  var items: [String] = ["Viper", "X", "Games"]
  
  override func viewDidLoad() {
    super.viewDidLoad()
    // Do any additional setup after loading the view, typically from a nib.
    
    tableView.frame         =   CGRect(x:0, y:50, width:320, height:200);
    tableView.delegate      =   self
    tableView.dataSource    =   self
    
    tableView.register(UITableViewCell.self, forCellReuseIdentifier: "cell")
    
    self.view.addSubview(tableView)
  }
  
  func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
    return self.items.count
  }
  
  func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
    
    let cell = tableView.dequeueReusableCell(withIdentifier: "cell")! as UITableViewCell
    
    cell.textLabel?.text = self.items[indexPath.row]
    
    return cell
    
  }
  
  func tableView(_ tableView: UITableView, didSelectRowAt indexPath: IndexPath) {
    print("You selected cell \(indexPath.row)!")
  }
  
 
  
  
}

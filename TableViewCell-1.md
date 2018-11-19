
import UIKit

class ViewController: UIViewController, UITableViewDelegate, UITableViewDataSource {
  
  let products = ["iPhone", "iPad", "MacBook", "AppleWatch", "AppleTV", "MacBook Pro", "MackBook Air"]
  
  override func viewDidLoad() {
    super.viewDidLoad()
    
    view.backgroundColor = UIColor.green
    
    let tableView = UITableView()
    tableView.frame = CGRect(x: 0, y: 50, width: self.view.frame.width, height: self.view.frame.height)
    tableView.delegate = self
    tableView.dataSource = self
    
    self.view.addSubview(tableView)
    
    tableView.register(UITableViewCell.self, forCellReuseIdentifier: "cell")
    
    
  }
  
  func numberOfSections(in tableView: UITableView) -> Int {
    return 1
  }
  
  func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
    
    return products.count
  }
  
  func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
    
    let cell = tableView.dequeueReusableCell(withIdentifier: "cell", for: indexPath)
    cell.textLabel?.text = products[indexPath.row]
    return cell
  }
}

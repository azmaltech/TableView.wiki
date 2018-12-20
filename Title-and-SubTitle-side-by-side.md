    override func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
    
        var cell = UITableViewCell(style: .value1, reuseIdentifier: nil)
        cell.detailTextLabel?.text = Category.loveArray[indexPath.row]
       // cell.detailTextLabel?.textAlignment = .left
        
        cell.textLabel?.text = Category.titleArray[indexPath.row]
        
        return cell
    }
